>  针对该文档有几点说明：  

> 1. json 代码的注释是为了方便说明写的，实际环境是不允许有注释的
>
> 2. 下面内容不能保证完全的正确性，但都是我测试过的，基本是正确的
>
> 3. 文档中遇到 `you must do` 时， 为必须执行的操作，这些操作如执行命令，修改配置项等等.其他的为相关知识解释与扩展。
>
> 4. 文档中有涉及到文件目录时，请相应的替换成你自己的目录，包括各个安装目录，项目目录等

## 安装git 分布式版本控制系统

```
// (1 you must do

下载安装git客户端,下载地址见下方。

// end you must do 1)
```
[下载地址](https://git-scm.com/download/win)  

常用的命令：
```
//当前文件夹的所有修改添加至暂存区
git add .

//提交到本地仓库
git commit -m "对这次提交的说明内容"

//提交到远程仓库
git push origin master

//查看状态
git status
```
这里不多说，参考[Git使用教程](http://www.cnblogs.com/tugenhua0707/p/4050072.html)

## 下载源码

```
//(2 you must do

// 打开`git bash`,进入网站根目录，如我的`xampp`集成环境是`E:\xampp\xampp\htdocs`
cd E:\xampp\xampp\htdocs
git clone git@github.com:newbetagroup/orderManage.git

// end you must do 2)
```

## composer 安装

> `Composer`是 PHP 用来管理依赖（dependency）关系的工具。

以我的`xampp`集成环境为例：
```
//(3 you must do

//1. 查看php.ini, 确保下面几个模块启用
extension=php_openssl.dll, 
extension=php_curl.dll, 
extension=php_sockets.dll

// 2. 还是php.ini, 找到 extension_dir 和 browscap
extension_dir = "\xampp\php\ext"
browscap = "\xampp\php\extras\browscap.ini"
// In this case, the XAMPP is installed in drive E. Change this your own installed drive.
extension_dir = "E:\xampp\php\ext"
browscap = "E:\xampp\php\extras\browscap.ini"

// 3. 从 https://getcomposer.org/Composer-Setup.exe 下载并按提示安装


// (可选)4. 更换为国内镜像源
composer config -g repositories.packagist composer http://packagist.phpcomposer.com
// 同时修改项目composer.json的config
"secure-http": false
//及加上
"repositories": [
    {"type": "composer", "url": "http://packagist.phpcomposer.com"},
    {"packagist": false}
]

//end you must do 3)
```

下载安装完`composer`以后
```
//(4 you must do

cd cd E:/xampp/xampp/htdocs/ordermanage
composer install

// end you must do 4)
```

`composer install` or `composer update` 是根据`composer.json`文件进行下载更新依赖包的

### 稍稍解释下该项目的`composer.json`
```
{
    "name": "laravel/laravel",      // 供应商名/项目名
    "description": "The Laravel Framework.",    //描述
    "keywords": ["framework", "laravel"],
    "license": "MIT",
    "type": "project",      // 当前包是一个项目
    "require": {            //必须的依赖包， 不满足时会失败
        "php": ">=5.5.9",
        "laravel/framework": "5.1.*",
        "dingo/api": "1.0.*@dev",
        "barryvdh/laravel-ide-helper": "^2.2",
        "barryvdh/laravel-debugbar": "^2.3",
        "maatwebsite/excel": "~2.0.0",
        "milon/barcode": "^5.1"
    },
    "require-dev": {        //额外的依赖包，如测试所需 composer install --no-dev 或者 composer update --no-dev 可跳过里面的包
        "fzaninotto/faker": "~1.4",
        "mockery/mockery": "0.9.*",
        "phpunit/phpunit": "~4.0",
        "phpspec/phpspec": "~2.1"
    },
    "autoload": {       // 自动加载映射
        "classmap": [       //自动加载的 classmap 方式，在install或update时映射到vendor/composer/autoload_classmap.php  比如你要引入额外的类，插件等时可以这么做
            "database"
        ],
        "psr-4": {      //psr-4规范， 我理解为命名空间和文件路径的对应。
            "App\\": "app/"     //如这里，app文件夹下的命名空间在App下的都会被自动加载。 需要注意的是 "App\\" 这个"\\"是必须的
        }
    },
    "autoload-dev": {   //通常用于自动加载 测试
        "classmap": [
            "tests/TestCase.php"
        ]
    },
    "scripts": {    //在安装过程中各个阶段挂接脚本
        "post-root-package-install": [
            "php -r \"copy('.env.example', '.env');\""
        ],
        "post-create-project-cmd": [
            "php artisan key:generate"
        ],
        "post-install-cmd": [
            "Illuminate\\Foundation\\ComposerScripts::postInstall",
            "php artisan optimize"
        ],
        "post-update-cmd": [
            "Illuminate\\Foundation\\ComposerScripts::postUpdate",
            "php artisan optimize"
        ]
    },
    "config": {
        "preferred-install": "dist", //安装方法，有 source、dist、auto dist方式貌似比source快些？  composer install --prefer-dist
        "secure-http": false    //由于资源库必须是https，中国镜像是http,所以这里设置为false 文档里并没有提到这个设置。该解决方案来源于google。
    },
    "repositories": [       //使用自定义的包资源库
        {       ////这里使用中国镜像
            "type": "composer", 
            "url": "http://packagist.phpcomposer.com"
            
        },
        {
        "packagist": false  //设置成false后将不再从原本composer源寻找包
        }
    ]
}

```

> 上边有autoload里有个`psr-4`, 解释下`psr-0` 和 `psr-4`这两种自动加载规范的区别

比如说在`composer.json`中我这样定义了:
```
{
    "autoload": {
        "psr-4": {
            "zwb\\": "./src/"
        }
    }
}
```
使用 `use zwb\testClass`, 对应`src/testClass.php`.

使用`use zwb\test\testClass`, 对应`src/test/testClass.php`.

上面是psr-4的对应规则. 那psr-0是什么样的呢?
```
{
    "autoload": {
        "psr-0": {
            "zwb\\": "./src/"
        }
    }
}
```
使用`use zwb\testClass`, 对应`src/zwb/testClass.php`.
使用`use zwb\test\testClass`, 对应`src/zwb/test/testClass.php`.

显然，`psr-0`的目录路径更深, 推荐`psr-4`自动加载规范

> 更多内容查看[composer中文文档](http://docs.phpcomposer.com/04-schema.html)


## laravel配置等
```
(5 you must do

//拷贝根目录下的.env.example成.env, 修改下面的配置项
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_DATABASE=
DB_USERNAME=root
DB_PASSWORD=

// 自动生成.env 的 APP_KEY, 命令行里执行
php artisan key:generate

//执行完key:generate后你的.env配置文件的APP_KEY应该是随机的32位字符串
APP_KEY=oXlla8AUwAcuP7y2kYPPIwYdu8Ciqxlk

// end you must do 5)
```

## 安装 node.js

后边所用的`npm`,`bower`都依赖于`node`执行环境


> [windowsX64 node地址](https://nodejs.org/en/) 

```
// (6 you must do

// 下载安装node，地址见上方，选择`LTS`版本的 `nodejs` 安装后, 已经自带了 `npm@3.10.10`

// end you must do 6)
```

## npm install

> npm 这里主要用于加载前端构建所需资源包，如`gulp`等

`npm install`, `npm update` 是根据`package.json`文件进行下载更新依赖包的, 下载下来的包默认放在`node_modules`文件夹

> 项目的根目录下面的`package.json`文件，定义了这个项目所需要的各种模块，以及项目的配置信息（比如名称、版本、许可证等元数据）。`npm install`命令根据这个配置文件，自动下载所需的模块，也就是配置项目所需的运行和开发环境。

### 对`package.json`字段的部分解释

> This document is all you need to know about what's required in your package.json file. It must be actual JSON, not just a JavaScript object literal.

```
{
  "name": "ordermanagesystem",  //name 和 version 是必须的。name的rules: 1. 少于214个字符 2. 不能以.或_开头 3. 新的package名字里不能有大写字母 4. the name can't contain any non-URL-safe characters.
  "version": "1.0.0",   // 遵守“大版本.次要版本.小版本”的格式 (https://github.com/npm/node-semver)
  "description": "订单管理系统",
  "private": true,  //私有
  "devDependencies": {      // 项目开发所需要的模块
    "angular-mocks": "^1.5.2",
    "jasmine-core": "^2.4.1",
    "karma": "^0.13.22",
    "karma-babel-preprocessor": "~4.0.0",
    "karma-browserify": "^4.0.0",
    "karma-chrome-launcher": "^0.2.3",
    "karma-jasmine": "^0.3.8",
    "karma-ngannotate-preprocessor": "^0.1.2",
    "karma-phantomjs-launcher": "^1.0.0",
    "laravel-elixir-karma": "^0.2.2",
    "ng-describe": "^1.8.0",
    "phantomjs-prebuilt": "^2.1.6",
    "stringify": "^3.1.0",
    "vinyl-buffer": "~1.0.0",
    "vinyl-source-stream": "~1.0.0"
  },
  "dependencies": {         // 项目运行所依赖的模块
    "gulp-add-src": "^0.2.0",
    "gulp-concat": "^2.6.0",
    "gulp-sourcemaps": "^1",
    "gulp-uglify": "^1",
    "gulp-util": "^3.0.3",
    "babel": "^4.0.2",
    "babel-core": "^6.4.5",
    "babel-loader": "^6.2.1",
    "babel-preset-es2015": "^6.3.13",
    "babelify": "^5.0.3",
    "browserify": "~8.1.3",
    "gulp": "^3.8.8",
    "webpack": "^1.12.11",
    "webpack-dev-server": "^1.14.1",
    "webpack-stream": "^3.1.0",
    "eslint": "^1.10.3",
    "eslint-plugin-angular": "^0.15.0",
    "gulp-concat-sourcemap": "^1.3.1",
    "gulp-cssnano": "^2.1.1",
    "gulp-eslint": "^1.1.1",
    "gulp-filter": "^1.0.2",
    "gulp-htmlmin": "^1.3.0",
    "gulp-if": "^1.2.5",
    "gulp-ng-annotate": "^1",
    "gulp-ng-html2js": "^0.2.0",
    "gulp-notify": "^2.0.0",
    "laravel-elixir": "^5.0.0",
    "laravel-elixir-livereload": "^1.1.1",
    "main-bower-files": "^2.1.0",
    "underscore": "^1.8.3"
  },
  "keywords": [
    "订单"
  ],
  "engines": {
    "npm": ">=3"
  },
  "author": "newbeta",
  "license": "ISC"
}
```

> 注意到版本前的符号。 解释如下：(`composer.json` 与 `bower.json` 同)  
- 指定版本：比如`1.2.2`，遵循“大版本.次要版本.小版本”的格式规定，安装时只安装指定版本。
- 波浪号（tilde）+指定版本：比如`~1.2.2`，表示安装`1.2.x`的最新版本（不低于`1.2.2`），但是不安装`1.3.x`，也就是说安装时不改变大版本号和次要版本号。
- 插入号（caret）+指定版本：比如`ˆ1.2.2`，表示安装`1.x.x`的最新版本（不低于`1.2.2`），但是不安装`2.x.x`，也就是说安装时不改变大版本号。需要注意的是，如果大版本号为0，则插入号的行为与波浪号相同，这是因为此时处于开发阶段，即使是次要版本号变动，也可能带来程序的不兼容。
- `latest`：安装最新版本。

更多参见[semver](https://docs.npmjs.com/misc/semver)

以下都是有效的
```
{ "dependencies" :
  { "foo" : "1.0.0 - 2.9999.9999"
  , "bar" : ">=1.0.2 <2.1.2"
  , "baz" : ">1.0.2 <=2.3.4"
  , "boo" : "2.0.1"
  , "qux" : "<1.0.0 || >=2.3.1 <2.4.5 || >=2.5.2 <3.0.0"
  , "asd" : "http://asdf.com/asdf.tar.gz"
  , "til" : "~1.2"
  , "elf" : "~1.2.3"
  , "two" : "2.x"
  , "thr" : "3.3.x"
  , "lat" : "latest"
  , "dyl" : "file:../dyl"
  }
}
```

> 关于参数更多更详尽的解释：[package.json](https://docs.npmjs.com/files/package.json) [中文](https://github.com/ericdum/mujiang.info/issues/6/)

### 单独安装一个模块
```
npm install packagename --save  //写入 dependencies 属性
npm install packagename --save-dev //写入 devDependencies 属性
```

### 使用镜像(可选)
```
// npm install 各种问题
//直接换成镜像
npm install -g cnpm --registry=https://registry.npm.taobao.org

//如上安装完了npm的淘宝提供的镜像，此后可以用cnpm代替npm

cnpm install
```

```
// (7 you must do

//在命令行执行命令
// 中国镜像
npm install -g cnpm --registry=https://registry.npm.taobao.org

cnpm install

// end you must do 7)
```

### `npm`常用的命令
**如要查看某一个命令的详细信息，`terminal` 中可以使用`npm help`, 如`npm help install`**

命令 | 解释
---|---
`npm install` | 安装模块
`npm uninstall` | 卸载模块
`npm update` | 更新模块
`npm outdated` | 检查模块是否已经过时
`npm ls` | 查看安装的模块
`npm init` | 在项目中引导创建一个`package.json`文件
`npm help` | 查看某条命令的详细帮助
`npm root` | 查看包的安装路径
`npm config` | 管理npm的配置路径
`npm cache` | 管理模块的缓存
`npm start` | 启动模块
`npm stop` | 停止模块
`npm restart` | 重新启动模块
`npm test` | 测试模块
`npm version` | 查看模块版本，查看某一个包:`npm view 包名 version`
`npm view` | 查看模块的注册信息
`npm adduser` | 登录npm社区
`npm publish` | 发布模块
`npm access` | 在发布的包上设置访问级别

## 安装`bower`

> `bower` a package manager for the web， 主要用于管理浏览器端资源，如`jquery`包等

### 全局安装 `bower`
```
// (8 you must do

cnpm install bower -g

// end you must do 8)
```

> `bower install`, `bower update`是根据`bower.json`文件进行下载更新依赖包的

下面稍稍解释下这个文件
```
{
  "name": "ordermanagesystem",
  "description": "订单管理系统",
  "authors": "newbeta",
  "dependencies": {     // 
    "jquery": "~2.2.x",
    "bootstrap": "~3.3.7",
    "font-awesome": "^4.5.0",
    "angular": "1.6.2",
    "angular-ui-router": "~0.3.1",
    "angular-sanitize": "^1.4.8",
    "angular-touch": "^1.6.2",
    "angular-animate": "^1.6.2",
    "angular-bootstrap": "^2.5.0",
    "oclazyload": "^1.1.0",
    "angular-dialog-service": "^5.3.0",
    "textAngular": "^1.5.16",
    "ng-table": "1.0.0-beta.9"
  }
}
```

### 下载依赖包
```
// (9 you must do
bower install
//error
bower angular-ui-router#~0.3.1  ENOGIT git is not installed or not in the PATH

//解决
git config --system http.sslverify false
//or 将git加入系统环境变量(推荐)， 如下，替换成你的git安装路径
E:\git\Git\bin;E:\git\Git\cmd

bower install

//在安装bootstrap时发生错误：Stack trace: Error: EPERM, unlink.  google 后去除了npm 的缓存，再次 bower install 顺利。
npm cache clean

// end you must do 9)
```

安装的包默认放在`bower_compontents`目录下。注意到项目根目录下我建了一个`.bowerrc`文件，可以用于配置bower,如安装目录、超时等。内容如下
```
{
  "directory": "resources/assets/bower" // 安装目录
}
```

全部包下载完以后，需要改两个地方
```
//(10 you must do

// 1. text-angular  找到resources/assets/bower/textAngular/.bower.json
"main": [
    "./dist/textAngular.js",
    "./dist/textAngular-sanitize.js",
    "./dist/textAngularSetup.js",
    "./dist/textAngular.css"
  ]
 // textAngular-sanitize 与 angular-sanitize 重，删除
 "main": [
    "./dist/textAngular.js",
    "./dist/textAngularSetup.js",
    "./dist/textAngular.css"
  ]
  
 // 针对ng-table  这是因为一开始开发项目的时候页面用的是blade而不是html, 界定符{{}} 冲突了。
{{getFilterPlaceholderValue(filter, name)}}
//全部改成
[: getFilterPlaceholderValue(filter, name) :]

//建议在上边修改完后，bower.json 的 text-angular 改成固定版本，这样再 bower update 时就不需要再改。

// end you must do 10)
```

> 查看[bower configuration](https://bower.io/docs/config/)

### bower的常用命令

命令 | 解释
--- | ---
cache|bower缓存管理
help|显示Bower命令的帮助信息
home|通过浏览器打开一个包的github发布页
info|查看包的信息
init|创建bower.json文件
install|安装包到项目
link|在本地bower库建立一个项目链接
list|列出项目已安装的包
lookup|根据包名查询包的URL
prune|删除项目无关的包
register|注册一个包
search|搜索包
update|更新项目的包
uninstall|删除项目的包

**Options:**

    -f, --force             Makes various commands more forceful
    -j, --json              Output consumable JSON
    -l, --loglevel          What level of logs to report
    -o, --offline           Do not hit the network
    -q, --quiet             Only output important information
    -s, --silent            Do not output anything, besides errors
    -V, --verbose           Makes output more verbose
    --allow-root            Allows running commands as root
    -v, --version           Output Bower version
    --no-color              Disable colors


## 安装 `gulp`
> `gulp` 自动化构建工具, 从而提高效率
```
// (11 you must do

// 全局安装 gulp
cnpm install -g gulp

// end you must do 11)
```

这里是全局的安装，在前面`npm install`时其实已经在项目里安装了`gulp`。
```
G:\xampp\htdocs\orderManage>npm view gulp version
3.9.1
```

注意到根目录下有个`gulpfile.js`， `gulp`就是根据这个文件执行`task`的。`laravel`扩展了一个[`laravel-elixir`](https://github.com/laravel/elixir)服务，使得`gulp`优雅些。

[`laravel-elixir`的官方文档](https://laravel.com/docs/5.1/elixir)
OR
[在 Laravel 项目中使用 Glup 之 Laravel-Elixir](https://segmentfault.com/a/1190000004855538#articleHeader7)

执行`task`
```
//(12 you must do

gulp

// end you must do 12)
```

> 此时，访问该网站，已经能正常运行了。下面是gulp的补充。

当然也可以执行单个`task`
```
// bower-js 是我在 ./tasks/bower.task.js 中的一个 task, 作用是将前面bower 的包的js进行整合
gulp bower-js
```

如果要压缩， 加上`--production`
```
//当用于生产环境时， 替代 gulp
gulp --production
```

监视。当任务中文件有被修改时，会自动执行`task`
```
gulp watch
```

查看`./node_modules/laravel-elixir/tasks/`文件夹，`laravel-elixir`已经写好了很多的`task`， 如`scripts()`可以将js combine到一个指定文件，`copy()`用于复制文件或文件夹，`version()`对指定文件增加版本号。

有个小技巧， 如果你使用的`PhpStorm`，鼠标位置在`gulpfile.js`上右键，可以显示所有`tasks`和打断点调试。[PhpStorm 2016.3 Help/Run/Debug Configuration: Gulp.js](https://www.jetbrains.com/help/phpstorm/2016.3/run-debug-configuration-gulp-js.html)

### `gulp`模块的方法
#### `src()`
gulp模块的src方法，用于产生数据流。它的参数表示所要处理的文件，这些指定的文件会转换成数据流。参数的写法一般有以下几种形式。

    js/app.js：指定确切的文件名。
    js/*.js：某个目录所有后缀名为js的文件。
    js/**/*.js：某个目录及其所有子目录中的所有后缀名为js的文件。
    !js/app.js：除了js/app.js以外的所有文件。
    *.+(js	css)：匹配项目根目录下，所有后缀名为js或css的文件。
    src方法的参数还可以是一个数组，用来指定多个成员。
    
#### `dest()`
dest方法将管道的输出写入文件，同时将这些输出继续输出，所以可以依次调用多次dest方法，将输出写入多个目录。如果有目录不存在，将会被新建。
```
gulp.src('./client/templates/*.jade')
  .pipe(jade())
  .pipe(gulp.dest('./build/templates'))
  .pipe(minify())
  .pipe(gulp.dest('./build/minified_templates'));
```

dest方法还可以接受第二个参数，表示配置对象。
```
gulp.dest('build', {
  cwd: './app',
  mode: '0644'
})
配置对象有两个字段。cwd字段指定写入路径的基准目录，默认是当前目录；mode字段指定写入文件的权限，默认是0777。
```

#### task()
task方法用于定义具体的任务。它的第一个参数是任务名，第二个参数是任务函数。下面是一个非常简单的任务函数。
```
gulp.task('greet', function () {
   console.log('Hello world!');
});
```

task方法还可以指定按顺序运行的一组任务。
```
gulp.task('build', ['css', 'js', 'imgs']);
```

上面代码先指定build任务，它由`css`、`js`、`imgs`三个任务所组成，task方法会并发执行这三个任务。注意，由于每个任务都是异步调用，所以没有办法保证js任务的开始运行的时间，正是css任务运行结束。

如果希望各个任务严格按次序运行，可以把前一个任务写成后一个任务的依赖模块。

```
gulp.task('css', ['greet'], function () {
   // Deal with CSS here
});
```

上面代码表明，css任务依赖greet任务，所以css一定会在greet运行完成后再运行。

task方法的回调函数，还可以接受一个函数作为参数，这对执行异步任务非常有用。
```
// 执行shell命令
var exec = require('child_process').exec;
gulp.task('jekyll', function(cb) {
  // build Jekyll
  exec('jekyll build', function(err) {
    if (err) return cb(err); // return error
    cb(); // finished task
  });
});
```

如果一个任务的名字为default，就表明它是“默认任务”，在命令行直接输入gulp命令，就会运行该任务。

```
gulp.task('default', function () {
  // Your default task
});

// 或者

gulp.task('default', ['styles', 'jshint', 'watch']);
```
执行的时候，直接使用gulp，就会运行styles、jshint、watch三个任务。

#### watch()
watch方法用于指定需要监视的文件。一旦这些文件发生变动，就运行指定任务。
```
gulp.task('watch', function () {
   gulp.watch('templates/*.tmpl.html', ['build']);
});
```
上面代码指定，一旦templates目录中的模板文件发生变化，就运行build任务。

watch方法也可以用回调函数，代替指定的任务。
```
gulp.watch('templates/*.tmpl.html', function (event) {
   console.log('Event type: ' + event.type);
   console.log('Event path: ' + event.path);
});
```

另一种写法是`watch`方法所监控的文件发生变化时（修改、增加、删除文件），会触发`change`事件。可以对`change`事件指定回调函数。

```
var watcher = gulp.watch('templates/*.tmpl.html', ['build']);

watcher.on('change', function (event) {
   console.log('Event type: ' + event.type);
   console.log('Event path: ' + event.path);
});
```

除了change事件，watch方法还可能触发以下事件。

    end：回调函数运行完毕时触发。
    error：发生错误时触发。
    ready：当开始监听文件时触发。
    nomatch：没有匹配的监听文件时触发。

watcher对象还包含其他一些方法。

    watcher.end()：停止watcher对象，不会再调用任务或回调函数。
    watcher.files()：返回watcher对象监视的文件。
    watcher.add(glob)：增加所要监视的文件，它还可以附件第二个参数，表示回调函数。
    watcher.remove(filepath)：从watcher对象中移走一个监视的文件。

最后附上gulp的常用插件及简单用法[传送门](https://github.com/newbetagroup/orderManage/wiki/gulp%E5%B8%B8%E7%94%A8%E6%8F%92%E4%BB%B6%E5%8F%8A%E7%AE%80%E5%8D%95%E4%BD%BF%E7%94%A8)




> 后记： 到这里这篇文档就结束了，涉及内容和工具比较多，不懂的地方需结合代码反复研读，并善于使用goole。好了，下班~