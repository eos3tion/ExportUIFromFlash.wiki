# fla文件说明
fla文件的库中，只有设置为导出的组件，数据才会被导出  

## 公共库 lib.fla
所有的公共控件都放lib.fla中  

## 库中元件命名规范
所有面板命名按AS3或者Java的包、类命名规范。  
包全部小写，类名首字母大写。  
所有控件或者面板，都以ui包开头：  
如红色按钮ui.btn.RedButton  
### 控件
所有控件，包路径第二位，如上例ui.**btn**.RedButton，其中**btn**作为控件标识  
RedButton作为控件名称  
控件导出脚本通过识别第二位来处理导出规则  
控件允许单帧或者多帧，控件的解析根据实际需求自行定义  
### 面板(Panel)/二级面板(Dele)（页签选中后的子面板）  
面板通过后缀进行识别，所有的面板必须以Panel（一级面板）或者Dele（二级/三级...面板）结尾  
所有面板一般用于项目中的模块  
包路径第二位，如ui.**shangcheng**.ShangChengPanel，其中**shangcheng**代表模块名称  
ShangChengPanel为面板名称  

