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
* sign (required): request digital signature. MD5 hash of the parameters joined together.
* callback: callback for JSONP request
* access_key: user authorization key, most likely for user account specific actions (not required for public calls)

# Video info request
Endpoint: /view (XML or JSON)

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