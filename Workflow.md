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

## 准备

