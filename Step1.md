
Step1. 支持用户上传图片到云服务器
===============================

*上一步：[Step0. 初始化 Node 源码，使线上可访问](https://github.com/qcourse/node-project-4/wiki/Step0)* 

> 本步骤完整源码在 [workflow/step-1](https://github.com/qcourse/node-project-4/tree/workflow/step-1) 分支上，提交记录为 [`e027e28`](https://github.com/qcourse/node-project-4/commit/e027e28baff4db34d11f075c674b6ff49cab7455)

现在，我们要先支持用户把图片上传到服务器上。

用户上传图片的流程图如下。

![上传流程图](https://cloud.githubusercontent.com/assets/1901286/14253948/2e5055ca-fac0-11e5-96a5-d9173ce81fd8.png)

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

module.exports = upload;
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

[使用 SecureFX 同步源码到 CVM](http://jingyan.baidu.com/article/fedf0737181d1b35ac8977c0.html) 后，PM2 会自动重启应用。

使用 Postman 提交报文，其中 image 字段包含图片。

![Postman 提交](https://cloud.githubusercontent.com/assets/1901286/14318427/583ca82c-fc3f-11e5-984a-7c8921b84bc5.png)

在服务器上使用 `pm2 logs`，可以看到日志有如下输出：

```log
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
![日志截图](https://cloud.githubusercontent.com/assets/1901286/14318416/4dbbc3ba-fc3f-11e5-8ba1-a83d3cdde506.png)

此时，查看上传目录，可以看到文件已经能成功地上传到服务器上。

*下一步：[Step2. 把上传的图片存储到腾讯云 COS 服务中](https://github.com/qcourse/node-project-4/wiki/Step2)*