### opencv版本：2.4.13.5
### opencv中的目录分布
    opencv中功能相关的都是在modules目录下的对应文件夹中，例如flann在flann目录下，
该目录下有的include包含了头文件，src中包含了实现代码
### IndexParams源代码
```
// miniflann.hpp
namespace cv
{

namespace flann
{

struct CV_EXPORTS IndexParams
{
    IndexParams();
    ~IndexParams();

    //以下所有函数都用于设置，查询，更改void* params属性
    std::string getString(const std::string& key, const std::string& defaultVal=std::string()) const;
    int getInt(const std::string& key, int defaultVal=-1) const;
    double getDouble(const std::string& key, double defaultVal=-1) const;

    void setString(const std::string& key, const std::string& value);
    void setInt(const std::string& key, int value);
    void setDouble(const std::string& key, double value);
    void setFloat(const std::string& key, float value);
    void setBool(const std::string& key, bool value);
    void setAlgorithm(int value);

    void getAll(std::vector<std::string>& names,
                std::vector<int>& types,
                std::vector<std::string>& strValues,
                std::vector<double>& numValues) const;

    void* params;
};
//k-means的生命  包括其参数默认值
struct CV_EXPORTS KMeansIndexParams : public IndexParams
{
    KMeansIndexParams(int branching = 32, int iterations = 11,
                      cvflann::flann_centers_init_t centers_init = cvflann::FLANN_CENTERS_RANDOM, float cb_index = 0.2f );
};

} }// namespace cv::flann




//miniflann.cpp
/*
*功能：获取IndexParams类中的params属性，并将其转化为cvflann::IndexParams[map<string,any>]类型
*/
static cvflann::IndexParams& get_params(const cv::flann::IndexParams& p)
{
    return *(cvflann::IndexParams*)(p.params);
}

namespace cv
{

namespace flann
{

using namespace cvflann; //cvflann命名空间内定义了：typedef std::map<std::string, any> IndexParams;
IndexParams::IndexParams()
{
    //为params申请一个map
    params = new ::cvflann::IndexParams();
}
/*
IndexParams的其他函数忽略  祥见源代码
*/

//KMeans初始化
KMeansIndexParams::KMeansIndexParams(int branching, int iterations,
                  flann_centers_init_t centers_init, float cb_index )
{
    ::cvflann::IndexParams& p = get_params(*this);
    p["algorithm"] = FLANN_INDEX_KMEANS;
    // branching factor
    p["branching"] = branching;
    // max iterations to perform in one kmeans clustering (kmeans tree)
    p["iterations"] = iterations;
    // algorithm used for picking the initial cluster centers for kmeans tree
    p["centers_init"] = centers_init;
    // cluster boundary index. Used when searching the kmeans tree
    p["cb_index"] = cb_index;
}

} }// namespace cv::flann
```
