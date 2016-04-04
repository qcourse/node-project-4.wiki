项目 4 构建过程
==============

在这个项目中，我们将使用 NodeJS 创建一个 Web 应用，支持用户上传照片以及维护其元数据。具体功能包括：

1. 支持上传图片到服务器，并且保存到腾讯云 COS 服务中
2. 保存图片访问信息以及元数据到腾讯云 MongoDB 中
3. 支持更新图片元数据
4. 列出所有图片记录，支持搜索以及分页
5. 支持记录并查询搜索关键字历史
6. 支持图片及其元数据的删除

下面，我们将一步步带领大家完成这个 Web 应用。

## 线上运行

目前项目 4 已经在线上运行，地址为 [http://project4.qcourse.net](http://project4.qcourse.net)。

项目对应的 HTTP 请求报文已经分享到 Postman 中，安装了 Postman 的同学可以直接导入或者运行。

```url
https://www.getpostman.com/collections/bf1a387c72503ec19560
```

[![Run in Postman](https://run.pstmn.io/button.svg)](https://app.getpostman.com/run-collection/bf1a387c72503ec19560)

开发过程中，可修改 Postman 的 HTTP 请求地址到自己项目对应的线上地址。

## 准备

### 知识

本项目假设开发者已经了解以下基础知识，项目开展过程中这些知识不再讲解：

* [NodeJS](https://nodejs.org/)
* [Express](http://expressjs.com/)
* [ES 2015](https://babeljs.io/docs/learn-es2015/)，本项目使用到包括但不限于箭头函数、字符串模板、Generator/Promise

### 工具

本项目使用到下列开发工具，读者可根据自身情况选择是否使用：

* [SecureCRT](https://www.vandyke.com/products/securecrt/) - 用于连接到腾讯云服务器，Linux 环境可以直接使用 ssh
* [SecureFX](https://www.vandyke.com/products/securefx/) - 用于同步开发环境代码到服务器上
* [PM2](https://github.com/Unitech/pm2) - 一个 NodeJS 应用容器，支持应用自动重启和 Watch 模式

### 云资源

本项目使用到的云资源包括：

1. 腾讯云 [CVM](http://www.qcloud.com/product/cvm.html) 1 台，配置 EIP
2. 腾讯云 [COS](http://www.qcloud.com/product/cos.html) 服务，创建 bucket 1 个
3. 腾讯云 [CMongo](http://www.qcloud.com/product/cmongo.html) 服务，需要提前[申请开通](http://manage.qcloud.com/dbexp/apply.php?product=mongodb)
4. （可选）腾讯云[注册域名](https://domains.qcloud.com/)一个，用于指向提供的服务。

## 开工

### Step0. 配置 nginx 以及初始化 Node 源码，使线上可访问

此步骤可参照之前的 nginx 配置方式，本项目 Node 应用在 3000 端口运行。项目的启动代码如下：

```js
// server.js
'use strict';

const express = require("express");

function start(port) {
    const app = express();
    
    // tells the client the server can work.
    app.get("/", (request, response) => {
        response.write("It works!");
        response.end();
    });
    app.listen(port || 3000);
}

start();

```

使用 PM2 运行上面的应用。

```bash
pm2 start server.js --watch
```

此时访问对应的线上地址，应该可以看到服务器输出了一句简单的 `"It works!"`。

### Step1. 支持用户上传图片到云服务器

用户上传图片的流程图如下。

![image](https://cloud.githubusercontent.com/assets/1901286/14253948/2e5055ca-fac0-11e5-96a5-d9173ce81fd8.png)

针对有文件上传的表单，表单的类型是 `multipart/form-data`。我们需要解析这种类型的表单。当前项目选用了 [multer](https://www.npmjs.com/package/multer) 来作为解析工具。

首先，使用 NPM 安装 `multer`:

```bash
npm init
npm install multer --save
```

紧接着，我们创建 `handle/upload.js` 来处理用户的上传请求：

```js
// handle/upload.js
'use strict';

const multer = require("multer");
const printer = require("../lib/printer");

function upload(request, response) {
    // initial a print util
    const print = printer(request, response);
    
    console.log("#0. Start processing upload...");
    // use multer to handle the upload process
    const processUpload = multer({ 
        dest: "/data/uploads/project4.qcourse.net",
        limits: {
            fileSize: 3 * 1024 * 1024, // support max size at 3M
        }
    }).single('image');
    processUpload(request, response, uploadToServer);
    
    function uploadToServer(uploadError) {
        
        if (uploadError) {
            print({ uploadError });
            return;
        }
        
        // check if any file uploaded
        const file = request.file;
        if (!file) {
            print({ msg: "file is required" });
            return;
        }
        console.log("#1. File uploaded to server:");
        console.log(JSON.stringify(file, null, 4));
        
        print({ file });
    }
}
```

这里使用到了一个本地上传目录，需要提前创建该目录。

```bash
mkdir -p /data/uploads/project4.qcourse.net
```

紧接着，在 `server.js` 添加对 `/upload` 的路由处理到 `handle/upload.js`

```js
// server.js
app.use("/upload", require("./handle/upload"));
```

同步源码到 CVM 后，PM2 会自动重启应用。此时使用 PM2 查看应用的日志：

```bash
pm2 logs
```

使用 Postman 提交报文，其中 image 字段包含图片，可以看到日志有如下输出：

```bash
#0. Start processing upload...
#1. File uploaded to server:
{
    "fieldname": "image",
    "originalname": "qq.png",
    "encoding": "7bit",
    "mimetype": "image/png",
    "destination": "/data/uploads/project4.qcourse.net",
    "filename": "9da14693467cc7e9ccd9170351a4ef65",
    "path": "/data/uploads/project4.qcourse.net/9da14693467cc7e9ccd9170351a4ef65",
    "size": 59482
}
```

此时，查看上传目录，可以看到文件已经能成功地上传到服务器上。

### Step2. 把上传的图片存储到腾讯云 COS 服务中

腾讯云对象存储服务（COS），适用于静态文件的存储。存储的静态文件会提供 CDN 加速，保障访问可靠性和速度。

在上一步中，我们已经把文件存储到了本地临时目录，在这一步，我们将要把它上传到 COS 服务中。

腾讯云提供了 COS 服务的 [Node SDK](http://www.qcloud.com/doc/product/227/Node.js%20SDK)