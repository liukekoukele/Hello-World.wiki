## 单目SLAM的初始化过程  
单目SLAM的自动初始化主要是通过对两帧之间的相对位置点进行三角测量来实现确定每个地图点的深度信息.这个过程不需要认为干预。
初始化过程主要包含一下步骤：

## 确定参考帧
首先对图像进行灰度处理，然后对图像提取ORB特征点，存储在Frame类中。
```
//关键类成员

cv::KeyPoint
{
  octave; // 该点从那层提取的
  pt;     //该点在图像中的像素坐标
  angle；  //该点的角度或者方向
  rospone;//该点的程度(分数)
}；

class Frame{
  vector<cv::KeyPoint>  mvKeys;  //所有特征点（包括原图和缩略图）
  cv::Mat  mDescriptors；         //所有特征点的描述   行数=mvKeys的大小
  vector<cv::KeyPoint>  mvKeysUn；//矫正后的点  如果配置文件中的Camera.k1 = 0  则与mvKeys相同
}

//最后将参考帧设置到mpInitializer中 后续的计算深度主要是在Initializer类内执行
mpInitializer =  new Initializer(mCurrentFrame,1.0,200);
```

## 使用当前帧尝试初始化SLAM
```
	// Find correspondences
	ORBmatcher matcher(0.9,true);//

	/*在mInitialFrame和mCurrentFrame中查找相匹配的特征点，匹配的特征点保存在mvIniMatches(vector<int>)中
        * mvIniMatches为与mInitialFrame中的每一个特征点都对应，如果该特征点没有被匹配上，则对应的值为-1  
	* 否则为mCurrentFrame中与之匹配的特征点的下标
	* 返回值 为两帧相匹配的特征点数量
	/*
	int nmatches = matcher.SearchForInitialization(mInitialFrame,mCurrentFrame,mvbPrevMatched,mvIniMatches,100);

        // Check if there are enough correspondences
        if(nmatches<100)
        {
            delete mpInitializer;
            mpInitializer = static_cast<Initializer*>(NULL);
            return;
        }

        cv::Mat Rcw; // Current Camera Rotation
        cv::Mat tcw; // Current Camera Translation
        vector<bool> vbTriangulated; // Triangulated Correspondences (mvIniMatches)
	/*根据两帧相匹配的特征点计算出每个特征点的深度信息  mvIniP3D保存每个特征点的三维坐标信息*/
        if(mpInitializer->Initialize(mCurrentFrame, mvIniMatches, Rcw, tcw, mvIniP3D, vbTriangulated))
        {
            for(size_t i=0, iend=mvIniMatches.size(); i<iend;i++)
            {
                if(mvIniMatches[i]>=0 && !vbTriangulated[i])
                {
                    mvIniMatches[i]=-1;
                    nmatches--;
                }
            }
        }
```

## 根据匹配点计算深度信息
根据匹配点计算相应的单应矩阵和基础矩阵。
具体计算就是随机选取8个匹配点，启动两个线程分别计算单应矩阵和基础矩阵.
```
    // Fill structures with current keypoints and matches with reference frame
    // Reference Frame: 1, Current Frame: 2
    mvKeys2 = CurrentFrame.mvKeysUn;

    mvMatches12.clear();
    mvMatches12.reserve(mvKeys2.size());
    mvbMatched1.resize(mvKeys1.size());

    /*
    * 将vMatches12中存储的匹配信息 提出为 <参考帧特征点下标,匹配帧特征点下标> 模式
    */
    for(size_t i=0, iend=vMatches12.size();i<iend; i++)
    {
        if(vMatches12[i]>=0)
        {
            mvMatches12.push_back(make_pair(i,vMatches12[i]));
            mvbMatched1[i]=true;
        }
        else
            mvbMatched1[i]=false;
    }

    const int N = mvMatches12.size();

    // Indices for minimum set selection
    vector<size_t> vAllIndices;
    vAllIndices.reserve(N);
    vector<size_t> vAvailableIndices;

    for(int i=0; i<N; i++)
    {
        vAllIndices.push_back(i);
    }

    // Generate sets of 8 points for each RANSAC iteration
    /*
    *为每个RANSAC迭代生成8个点的集合
    *每次都是利用这8个点进行单应矩阵和基本矩阵计算  各取最匹配的那个矩阵
    */
    mvSets = vector< vector<size_t> >(mMaxIterations,vector<size_t>(8,0));
    DUtils::Random::SeedRandOnce(0);
    for(int it=0; it<mMaxIterations; it++)
    {
        vAvailableIndices = vAllIndices;

        // Select a minimum set
        for(size_t j=0; j<8; j++)
        {
            int randi = DUtils::Random::RandomInt(0,vAvailableIndices.size()-1);
            int idx = vAvailableIndices[randi];

            mvSets[it][j] = idx;

            vAvailableIndices[randi] = vAvailableIndices.back();
            vAvailableIndices.pop_back();
        }
    }

    // Launch threads to compute in parallel a fundamental matrix and a homography
    vector<bool> vbMatchesInliersH, vbMatchesInliersF;
    float SH, SF;
    cv::Mat H, F;

    //计算单应矩阵
    thread threadH(&Initializer::FindHomography,this,ref(vbMatchesInliersH), ref(SH), ref(H));
    //计算基本矩阵
    thread threadF(&Initializer::FindFundamental,this,ref(vbMatchesInliersF), ref(SF), ref(F));

    // Wait until both threads have finished
    threadH.join();
    threadF.join();

    // Compute ratio of scores
    float RH = SH/(SH+SF);

    // Try to reconstruct from homography or fundamental depending on the ratio (0.40-0.45)
    //暂时未明白为什么要这么设置  论文中说：如果场景几乎时平面的，几乎是平面的,或者视差很低就用单应矩阵  否则用基本矩阵
    if(RH>0.40)
        return ReconstructH(vbMatchesInliersH,H,mK,R21,t21,vP3D,vbTriangulated,1.0,50); //求解单应矩阵
    else //if(pF_HF>0.6)
        return ReconstructF(vbMatchesInliersF,F,mK,R21,t21,vP3D,vbTriangulated,1.0,50); //求解基本矩阵

    /*vP3D中返回当前帧每个点的三维坐标信息*/
    return false;
```



