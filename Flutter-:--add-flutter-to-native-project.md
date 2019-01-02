# Part 1 ：以本地Module的形式加入现有的工程 

**优点**：可debug调试  可hot reload

**缺点**：团队所有成员均要安装flutter 及其附属工具 编译环境，并简单掌握flutter相关知识

Ps: Google官方实现文档 https://github.com/flutter/flutter/wiki/Add-Flutter-to-existing-apps

## Android

    1. 任意文件路径下 
      $ cd some/path/
      $ flutter create -t module my_flutter (或者 flutter create --template=module my_flutter)

![](https://github.com/abigpig/Objective-C/blob/master/imges/WechatIMG600.png)
   
    2.原生工程目录下settings.gradle:
      // MyApp/settings.gradle
         include ':app'                                     // assumed existing content
         setBinding(new Binding([gradle: this]))            // new
         evaluate(new File(                                 // new
         settingsDir.parentFile,                            // new
         'my_flutter/.android/include_flutter.groovy')      // new      


    3.原生工程目录下build.gradle:  
      // MyApp/app/build.gradle
         dependencies {
           implementation project(':flutter'):
         }

                                                       
![](https://github.com/abigpig/Objective-C/blob/master/imges/WechatIMG602.png)


# Part 2: 以第三方Library的形式加入现有的工程（ android : aar / iOS: .a ）

**优点**：团队 人员工作解耦 开发flutter的 开发原生android  开发原生 iOS的 ，各司其职。

**缺点**：团队中无flutter开发环境的，无法调试。