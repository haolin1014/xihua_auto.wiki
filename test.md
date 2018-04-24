#### Table of contents

- [1 Index](#1-Index)
    - [1.1  获取首页数据 - index](#11-index)
    - [1.2  更新信息 - updateFiled](#12-updatefiled)

- [2 UserMod](#2-UserMod)
    - [2.1  获取用户数据 - index](#21-index)


# 1 Index
## 1.1、index
* url:  user/index/index
* method : get
* desc : 获取首页数据
* param:

| 字段        |  类型  |  是否必传 |  默认值           | 说明  |
| ------------- |:-------------:|:-------------:|:-------------:|-----:|
|id|uint|是|/|广告id|
|name|string|否|'test'|名称|

* return:

```
example0:
{
    "code": 0,
    "msg": "success",
    "data": {
        "id": "1",
        "type": "1",
        "assetUrl": "https:\/\/img.tdf.ministudy.com\/2017\/10\/19\/nj42wdyqicmbwiylgjeb0onoljq3m1me.png",
        "linkUrl": "\/pages\/course\/course?courseId=1",
        "sort": "3",
        "title": "test",
        "desc": null,
        "creator": "shengaoqiang",
        "updater": "fenghaohan72",
        "status": "10",
        "createdAt": "1507866768",
        "updatedAt": "1512640558",
        "deletedAt": "0"
    }
}
```
## 1.2、updateFiled
* url:  user/index/update-filed
* method : post
* desc : 更新信息
* param:

| 字段        |  类型  |  是否必传 |  默认值           | 说明  |
| ------------- |:-------------:|:-------------:|:-------------:|-----:|
|id|int|是|/|广告id|

* return:

```
example0:
{
    "code": 10010005,
    "msg": "session not exists",
    "data": []
}
```
# 2 UserMod
## 2.1、index
* url:  user/user-mod/index
* method : get
* desc : 获取用户数据
* param:

| 字段        |  类型  |  是否必传 |  默认值           | 说明  |
| ------------- |:-------------:|:-------------:|:-------------:|-----:|
|id|int|是|/|广告id|
|name|string|否|'test'|名称|

* return:

```
example0:
{
    "code": 0,
    "msg": "success",
    "data": {
        "id": "1",
        "type": "1",
        "assetUrl": "https:\/\/img.tdf.ministudy.com\/2017\/10\/19\/nj42wdyqicmbwiylgjeb0onoljq3m1me.png",
        "linkUrl": "\/pages\/course\/course?courseId=1",
        "sort": "3",
        "title": "test",
        "desc": null,
        "creator": "shengaoqiang",
        "updater": "fenghaohan72",
        "status": "10",
        "createdAt": "1507866768",
        "updatedAt": "1512640558",
        "deletedAt": "0"
    }
}
```
