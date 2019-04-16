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

## Response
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