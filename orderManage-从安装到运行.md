## 下载源码
    git clone ....

## composer 安装
安装完以后
```
    composer install
```
## 安装 node.js
> [windowsX64 node地址](https://nodejs.org/en/)

选择`LTS`版本的 `nodejs` 安装后, 已经自带了 `npm@3.10.10`

## 安装 npm
```
// 我所遇到的问题
npm WARN deprecated line-numbers@0.2.0: Copy its ~20 LOC directly into your code instead.
npm WARN deprecated graceful-fs@2.0.3: graceful-fs v3.0.0 and before will fail on node releases >= v7.0. Please update to graceful-fs@^4.0.0 as soon as possible. Use 'npm ls
graceful-fs' to find it in the tree.
npm WARN deprecated minimatch@0.2.14: Please update to minimatch 3.0.2 or higher to avoid a RegExp DoS issue
npm WARN deprecated minimatch@2.0.10: Please update to minimatch 3.0.2 or higher to avoid a RegExp DoS issue
npm WARN deprecated graceful-fs@1.2.3: graceful-fs v3.0.0 and before will fail on node releases >= v7.0. Please update to graceful-fs@^4.0.0 as soon as possible. Use 'npm ls
graceful-fs' to find it in the tree.
npm WARN deprecated minimatch@0.3.0: Please update to minimatch 3.0.2 or higher to avoid a RegExp DoS issue
npm WARN deprecated minimatch@1.0.0: Please update to minimatch 3.0.2 or higher to avoid a RegExp DoS issue
npm WARN optional Skipping failed optional dependency /chokidar/fsevents:
npm WARN notsup Not compatible with your operating system or architecture: fsevents@0.3.8
npm ERR! Windows_NT 10.0.14393
npm ERR! argv "E:\\nodejs\\node.exe" "E:\\nodejs\\node_modules\\npm\\bin\\npm-cli.js" "install"
npm ERR! node v6.2.0
npm ERR! npm  v3.8.9

npm ERR! shasum check failed for C:\Users\summer\AppData\Local\Temp\npm-164636-91e5a5d2\registry.npmjs.org\connect\-\connect-1.9.2.tgz
npm ERR! Expected: 42880a22e9438ae59a8add74e437f58ae8e52807
npm ERR! Actual:   aa71e935590ce75f8f4baf7596c65bb8d2dcdd07
npm ERR! From:     https://registry.npmjs.org/connect/-/connect-1.9.2.tgz
npm ERR!
npm ERR! If you need help, you may report this error at:
npm ERR!     <https://github.com/npm/npm/issues>

npm ERR! Please include the following file with any support request:
npm ERR!     E:\xampp\xampp\htdocs\orderManage\npm-debug.log

//google 后各种。将原来6.2版本的nodejs卸载尝试重新安装 LTS 版的node.js@6.10.0 后解决。
```

## 安装 `gulp`
```
// 全局安装 gulp
npm install -g gulp
```