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
Endpoint: /view
Format: XML

## Parameters
* id: video ID without the "av" prefix, for example 850424
* page: page number

## Example response
```xml
<info>
  <tid>30</tid>
  <typename>VOCALOID·UTAU</typename>
  <arctype>Original</arctype>
  <play>61656</play>
  <review>1574</review>
  <video_review>646</video_review>
  <favorites>3831</favorites>
  <title>【苍穹试听曲】D!slodge【五维介质】</title>
  <allow_bp>0</allow_bp>
  <allow_feed>0</allow_feed>
  <allow_download>1</allow_download>
  <description>此曲将收录于星尘海伊苍穹三人专辑『天方夜谭Fairyland』。
号外！【五维介质2019官方公式服挂件】正在欢脱预售中(｡･◁･｡)ノ✡→http://t.cn/Ec5XmdA</description>
  <tag></tag>
  <pic>https://i1.hdslb.com/bfs/archive/afaf0bb6ba422cda438fb87f879b99e351196871.jpg</pic>
  <author>星尘Official</author>
  <mid>15817819</mid>
  <face>https://i0.hdslb.com/bfs/face/72c674676e7c897227b06968b095896b0e0d1062.jpg</face>
  <pages>1</pages>
  <instant_server>chat.bilibili.com</instant_server>
  <created>1549469122</created>
  <created_at>2019-02-07 00:05</created_at>
  <credit>--</credit>
  <coins>2710</coins>
  <spid></spid>
  <src>c</src>
  <cid>75069275</cid>
  <partname>dis_x264</partname>
  <part>dis_x264</part>
  <from>vupload</from>
  <type>vupload</type>
  <vid>vupload_75069275</vid>
  <offsite>http://share.acg.tv/flash.swf?aid=42807096&amp;amp;page=1</offsite>
  <list>
    <data>
      <page>1</page>
      <type>vupload</type>
      <part>dis_x264</part>
      <cid>75069275</cid>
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