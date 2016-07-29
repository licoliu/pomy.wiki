# pomy
* Source code: https://github.com/licoliu/pomy
* npm: https://www.npmjs.com/package/pomy

#### what
定义：项目对象模型(POM)，通过一段描述信息来管理项目的构建，报告和文档的前段软件项目管理工具。
	
#### why
目标：希望有一种标准化的方式构建项目，一个清晰的方式定义项目的组成，一个容易的方式发布项目的信息，以及一种简单的方式解决依赖。

#### 概要
它包含了:
* 一个项目对象模型 (Project Object Model)
* 一组标准集合
* 一个项目生命周期(Project Lifecycle)
* 一个依赖管理系统(Dependency Management System)

###### 文件结构
1. pomy默认的文件存放结构如下:

    ```            
    project //项目目录
        ├────pomy.json //配置文件 
        ├────src //源代码目录
        │  	  ├────main //工程源代码目录
        │  	  │    	├────js //工程js源代码目录
        │  	  │    	├────css //工程css源代码目录
        │  	  │    	├────less  //工程less源代码目录
        │  	  │    	├────sass  //工程sass源代码目录
        │  	  │    	├────images  //工程images目录 
        │  	  │    	├────template //工程html源代码目录
        │  	  │    	└────...
        │  	  └────test //单元测试目录   	 
        │       	└────js
        ├────lib   //依赖的库
        ├────classes //压缩后的js文件     
        └────target //输出目录，所有的产出物都存放在这个目录下 
              ├─────classes //压缩后的js文件
              ├─────site //构建出的site产物
              └─────...
    ```

> 采用"约定优于配置"的策略来减少修改配置的工作量，降低学习成本，更重要的是，给项目引入了统一的规范。

###### 配置文件：
pomy.json

###### 依赖管理

1. install, update, uninstall

    ```
	    $ pomy bower:install xxx
	    $ pomy bower:update xxx
	    $ pomy bower:uninstall xxx
    ```
2.

###### 生命周期

> pomy 有一个生命周期，当你运行 pomy package 的时候被调用。这条命令告诉 pomy 执行一系列的有序的步骤，直到到达你指定的生命周期。遍历生命周期旅途中的一个影响就是，pomy 运行了许多默认的插件目标，这些目标完成了像压缩打包这样的工作。

pomy预定义了许多的阶段（phase）,我们先来看完整的pomy生命周期（阶段描述）： 

1. clean lifecycle
    * pre-clean
    * clean
    * post-clean
2. default lifecycle
    * validate 验证项目是否正确，以及所有为了完整构建必要的信息是否可用,js语法扫描 
    * dependancy 使用bower管理依赖
    * initialize 添加jre库，（添加单元测试入口）
    * generate-sources 生成所有需要包含在编译过程中的源代码执行格式化
    * process-sources 处理源代码，比如过滤一些值，处理依赖的库文件，并整理至lib文件夹
    * generate-resources 生成所有需要包含在打包过程中的资源文件 
    * process-resources 复制并处理资源文件至目标目录，转换less，sass，scss，执行压缩合并css，images，fonts
    * compile 压缩合并js源代码 
    * process-classes 后处理compile后的文件，压缩合并lib库文件，添加支持cmd等
    * generate-test-sources 生成所有包含在测试编译过程中的测试源码 
    * process-test-sources 处理测试源码，比如过滤一些值 
    * generate-test-resources 生成测试需要的资源文件 
    * process-test-resources 复制并处理测试资源文件至测试目标目录 
    * test-compile 编译测试源码至测试目标目录 
    * test 使用合适的单元测试框架运行测试。这些测试应该不需要代码被打包或发布 
    * prepare-package 在真正的打包之前，执行一些准备打包必要的操作 
    * package 将编译好的代码打包成可分发的zip文件
    * pre-integration-test 执行一些在集成测试运行之前需要的动作。如建立集成测试需要的环境 
    * integration-test 如果有必要的话，处理包并发布至集成测试可以运行的环境 
    * post-integration-test 执行一些在集成测试运行之后需要的动作。如清理集成测试环境。 
    * verify 执行所有检查，验证包是有效的，符合质量规范 
    * install 安装包至npm或者bower，以备本地的其它项目作为依赖使用 
    * deploy 复制最终的包至远程仓库，共享给其它开发人员和项目（通常和一次正式的发布相关）并发送post请求至site站点记录发布记录
    
3. site lifecycle
    * pre-site
    * site
    * post-site
    * site-deploy

#### how
1. 创建一个pomy项目：

    ```
    $ mkdir pomy-test && cd pomy-test
    $ npm install pomy -g
    $ pomy archetype:create
    $ 编辑pomy.json配置文件
    $ pomy package
    ```

2. 克隆一个pomy项目（e.g. cdportal）并执行打包：

    ```
    $ git clone git@git.dev.sh.ctripcorp.com:cdportal/cd-surface.git static
    $ npm install pomy -g
    $ pomy package
    ```
    
3. 对项目代码进行格式化

    ```
    $ pomy format:js //格式化所有js
    $ pomy format:css //格式化所有css
    $ pomy format:skins //格式化所有皮肤下的资源文件
    $ pomy format:html //格式化所有html
    $ pomy format:test //格式化单元测试文件
    
    $ pomy format //格式化所有
    ```

4. 升级pomy

    ```
    $ pomy upgrade
    ```
    or
    ```
    $ pomy update:pomy
    ```

5. 修改pomy配置

    ```
    $ pomy config --update 1.3.3 --target local
    ```

6. 发布

    ```
    $ pomy deploy --target local/fat/uat/prod
    ```

7. clean

    ```
    $ pomy clean
    ```

8. site

    ```
    $ pomy site:deploy
    $ pomy site:run
    $ pomy site:stop
    $ pomy site:restart
    ```

9. jshint

    ```
    $ pomy jshint
    ```

