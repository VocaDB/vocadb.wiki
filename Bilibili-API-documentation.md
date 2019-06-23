Freely translated and interpreted from http://docs.bilibili.tv/wiki/%E5%88%86%E7%B1%BB:API

# API guidelines
1. Abuse with a large number of requests or test credentials is not allowed
2. Do not try to guess user credentials
3. Abuse of the API will result in a temporary ban (30 minutes ban)
4. API root is https://api.bilibili.com (previously, http://api.bilibili.tv/)
5. Only GET method is supported
6. Only UTF-8 encoding
7. User agent must in the form application/version (email), for example BiLiBiLi WP Client/1.0.0 (orz@loli.my)

# Common request parameters
* type (xml, json, jsonp): request type (default is json)
* appkey (required): application key
* sign (required?): request digital signature. MD5 hash of the parameters joined together.
* callback: callback for JSONP request
* access_key: user authorization key, most likely for user account specific actions (not required for public calls)

# Video info request
* Endpoint: /view
* Response format: XML or JSON
* Authentication required: Yes

This endpoint returns most of the video information, except duration (see below).

## Parameters
* id: video ID without the "av" prefix, for example 850424
* page: page number

## Example response (XML)
```xml
<info>
  <tid>30</tid>
  <typename>VOCALOID·UTAU</typename>
  <arctype>Original</arctype>
  <play>1470634</play>
  <review>96258</review>
  <video_review>53979</video_review>
  <favorites>110625</favorites>
  <title>【乐正绫原创】世末歌者【PV付/COSMOSⅡ】</title>
  <allow_bp>0</allow_bp>
  <allow_feed>0</allow_feed>
  <allow_download>1</allow_download>
  <description>自制
【词曲：COP/绘：唯Tu/影：saiqomo/logo：少年莫然、实拍素材：莫雪 冰镇甜豆浆/压制：ZHider】
世末歌者系列，部分系列曲：《世末积雨云》av1579079 ，《回音》av2711298 ，《hello&amp;amp;amp;bye，days》av3402945
具体走评论区。</description>
  <tag></tag>
  <pic>https://i2.hdslb.com/bfs/archive/8b7dfa54e4cb68dc0815bb95cfcba9a3433a9119.jpg</pic>
  <author>COPY</author>
  <mid>396194</mid>
  <face>https://i0.hdslb.com/bfs/face/24209be1f47fd2e843dd7b0b42581ea118f49d1c.jpg</face>
  <pages>1</pages>
  <instant_server>chat.bilibili.com</instant_server>
  <created>1472134541</created>
  <created_at>2016-08-25 22:15</created_at>
  <credit>--</credit>
  <coins>82418</coins>
  <spid></spid>
  <src>c</src>
  <cid>35302832</cid>
  <partname></partname>
  <part></part>
  <from>vupload</from>
  <type>vupload</type>
  <vid>vupload_35302832</vid>
  <offsite>http://share.acg.tv/flash.swf?aid=6009789&amp;amp;page=1</offsite>
  <list>
    <data>
      <page>1</page>
      <type>vupload</type>
      <part>1</part>
      <cid>35302832</cid>
      <weblink></weblink>
      <vid></vid>
      <has_alias></has_alias>
    </data>
  </list>
</info>
```

## Example response (JSON)
```json
{
    "tid": 30,
    "typename": "VOCALOID\u00b7UTAU",
    "arctype": "Original",
    "play": 1470646,
    "review": 96258,
    "video_review": 53979,
    "favorites": 110625,
    "title": "\u3010\u4e50\u6b63\u7eeb\u539f\u521b\u3011\u4e16\u672b\u6b4c\u8005\u3010PV\u4ed8\/COSMOS\u2161\u3011",
    "allow_bp": 0,
    "allow_feed": 0,
    "allow_download": 1,
    "description": "\u81ea\u5236\n\u3010\u8bcd\u66f2\uff1aCOP\/\u7ed8\uff1a\u552fTu\/\u5f71\uff1asaiqomo\/logo\uff1a\u5c11\u5e74\u83ab\u7136\u3001\u5b9e\u62cd\u7d20\u6750\uff1a\u83ab\u96ea \u51b0\u9547\u751c\u8c46\u6d46\/\u538b\u5236\uff1aZHider\u3011\n\u4e16\u672b\u6b4c\u8005\u7cfb\u5217\uff0c\u90e8\u5206\u7cfb\u5217\u66f2\uff1a\u300a\u4e16\u672b\u79ef\u96e8\u4e91\u300bav1579079 \uff0c\u300a\u56de\u97f3\u300bav2711298 \uff0c\u300ahello&amp;bye\uff0cdays\u300bav3402945\n\u5177\u4f53\u8d70\u8bc4\u8bba\u533a\u3002",
    "tag": null,
    "pic": "https:\/\/i2.hdslb.com\/bfs\/archive\/8b7dfa54e4cb68dc0815bb95cfcba9a3433a9119.jpg",
    "author": "COPY",
    "mid": 396194,
    "face": "https:\/\/i0.hdslb.com\/bfs\/face\/24209be1f47fd2e843dd7b0b42581ea118f49d1c.jpg",
    "pages": 1,
    "instant_server": "chat.bilibili.com",
    "created": 1472134541,
    "created_at": "2016-08-25 22:15",
    "credit": "--",
    "coins": 82418,
    "spid": null,
    "src": "c",
    "cid": 35302832,
    "partname": "",
    "part": "",
    "from": "vupload",
    "type": "vupload",
    "vid": "vupload_35302832",
    "offsite": "http:\/\/share.acg.tv\/flash.swf?aid=6009789&page=1",
    "list": [
        {
            "page": 1,
            "type": "vupload",
            "part": "1",
            "cid": 35302832,
            "weblink": "",
            "vid": "",
            "has_alias": false
        }
    ]
}
```

## Response contents
* play: number of views
* review: number of comments
* credit: number of ratings
* title: title
* description: description
* tag: list of tags
* pic: thumbnail URL
* pages: total number of pages
* author: username of the person who uploaded the video
* mid: user ID of the person who uploaded the video (?)
* cid: comments ID (http://comment.bilibili.tv/ <cid>. xml)
* offsite: URL to the offsite (embeddable) player
* create_at: when the video was uploaded

# Player request
* Endpoint: https://api.bilibili.com/x/player/pagelist
* Response format: JSON
* Authentication required: No

Most importantly, this endpoint can be used to get video duration.

## Parameters
* aid: Video ID without av prefix, for example 6009789.

## Example response
```json
{
  "code": 0,
  "message": "0",
  "ttl": 1,
  "data": [
    {
      "cid": 35302832,
      "page": 1,
      "from": "vupload",
      "part": "",
      "duration": 363,
      "vid": "",
      "weblink": "",
      "dimension": {
        "width": 1280,
        "height": 568,
        "rotate": 0
      }
    }
  ]
}
```