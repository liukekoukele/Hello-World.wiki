### blockly 文件属性
注：blockly每个明明空间对应一个文件，如：Blockly.option对应core/option.js文件

1. core/option.js  原子文件，不依赖其他文件
2. core/utils.js   依赖于Blockly.Touch   Goog.dom/events.BrowserFeature/math.Coordinate/userAgent
3. core/touch.js   依赖 Goog.events/events.BrowserFeature/string


### 各文件功能
1. core/option.js ：解析用户的配置选项
2. core/utils.js  ：
3. core/touch.js  ：处理整个blockly的触摸事件


### 注意事项
1. 如果在HTML中调用外部js文件，没有写在函数中的语句，都会在引入这个js文件之后就被执行，而不需要去调用；
2. window.addEventListener('load', Code.init);//会在页面加载的时候调用Code的init函数
3. goog.inherits(obj1,obj2); 设置obj1继承obj2；
4. 在js中 ‘！！’表示：如果值是false或者未定义都返回false  否则返回原值
