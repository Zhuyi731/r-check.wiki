Welcome to the r-check wiki!
# r-check 安装
npm install -g r-check

# r-check 基本使用  
使用r-check -v 查看版本号(当前版本@1.2.5)(规则与下文列出的规则已经有所不同)  
使用r-check -h 可以查看帮助信息  
运行r-check 检查目录下编码规范及翻译检查。
帮助信息显示如下  

 Usage: r-check <command> [options]

  Options:

    -V, --version                 output the version number  
    -P, --path [configfile path]  The path of your config file which should follow with the -P or --path option.  
    -S, --close-check             Close source code check.  
    -C, --close-css               Close css check.  
    -H, --close-html              Close html check.    
    -J, --close-js                Close js check.  
    -E, --close-encode            Close encode check.  
    -T, --check-translate         Open translate check.  
    -D, --debug,                  run in debug mode.  
    -h, --help                    output usage information  

  Commands:

    init                          generate eslint config file and r.config.js.  
    init-eslint                   generate eslint config file only.  

# r-check 配置文件生成方法  

1. 使用指令 r-check init  
   该指令将会生成3个文件，分别是r.config.js  &&  .eslintrc.js  &&  .eslintignore  
2. 使用指令 r-check init-eslint  
   该指令会生成两个文件，分别是.eslintrc.js  &&  .eslintignore  
3. 如果这三个文件已经存在于当前目录，r-check init不会重新生成配置文件。如果你需要更新这些文件的话，请使用r-check init --force来强制生成。

这三个文件的作用  
  r.config.js:用于配置翻译检查的参数以及html、css语法规范的检查配置。  
  .eslintrc.js:用于配置ESLint插件的语法规范检查规则(组内统一)。此规则同时也将应用于你的IDE（如果你装了ESLint插件的话）  
  .eslintignore:用于配置ESLint应该忽略的文件(比如node_modules)  


# r-check **命令选项** 
r-check指令后可以跟上一些选项来选择关闭某些检查  

### -M or --multifile  配置输出日志的格式  
>  输出的错误日志默认是单个文件的形式，保存在各自的文件夹下。
>  如果你偏好每个错误日志对应其错误的文件，请使用-M参数

e.g:
>  r-check -M

### -S or --close-check 关闭代码规范检查  
>  输入此指令后将不会检查代码规范    
>  包括html,css,js代码规范   

e.g:
>  r-check -S 

或者  

>  r-check --close-check

### -C or--close-css关闭css检查  
### -H or --close-html关闭html检查  
### -J or --close-js关闭js检查     
**注意：**所有的短指令是可以组合起来的  
但是长指令不可以  
e.g:
>  例如 r-check -CHJ

等价于

>  r-check -C -H -J

等价于

>  r-check --close-css --close-html --close-js  


### -E or --close-encode **关闭编码检查**  
编码检查会检查你的文件是否为UTF-8格式(有无BOM均可，但必须是UTF8)。  
以避免在前后台在编码格式上出现错误，以及在IE8下的显示问题。    
编码检查虽然是必须的，但是编码检查会进行大量的IO操作，建议检查一次确认没有问题之后手动关闭。  
e.g:  
>  r-check -E

### -T or --check-translate **开启翻译检查**  
因为不一定所有的产品需要翻译检查。  
当开启翻译检查却没有检查到语言包或者翻译检查的相关配置项时会报错。   
翻译检查的配置在r.config.js中配置。  
具体配置项如下:  

    //配置项中有重复的项是为了配置方便，避免出现混淆。请在每个检查下都配置一遍  
    module.exports = {
      "jsonAndCode": { //检查源码中每条翻译是否在json中都由对应的词条
         "jsonPath": "./app/common/lang",     //***必填   json文件的上级目录的上级目录   因为可能有多国语言的情况
         "codePath": "./app",                 //***必填  代码的路径，如果就是本地  输入./即可
         "logPath": "./errorLog"              //***选填  错误日志的路径，不填默认为 ./errorLog
       },
      "jsonAndExcel": { //检查json文件和excel文件的词条是否一一对应
         "jsonPath": "./app/common/lang", //***必填   json文件的上级目录的上级目录   因为可能有多国语言的情况
         "excelPath": "./docs/O3.xlsx",   //***必填   语言包的路径
         "logPath": "./errorLog",         //***选填   错误日志的路径，不填默认为 ./errorLog
         "defaultLang": "en",             //***必填   默认的语言，excel文件中以这种语言为基准
         "langToCheck": ["cn"]            //***必填   需要检查的语言项，必须要能在excel文件中找到
       },
      "checkDuplicate": { //检查excel中是否有重复的词条。重复词条会导致翻译的一对多问题
         "excelPath": "./test/O3.xlsx", //***必填   语言包的路径、
         "defaultLang": "en",           //***必填   默认的语言，excel文件中以这种语言为基准
         "logPath": "./errorLog"        //***选填   错误日志的路径，不填默认为 ./errorLo
       }
    };




