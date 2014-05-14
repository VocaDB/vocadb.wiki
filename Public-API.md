# Overview
VocaDB provides a public API for accessing artist, album and song information.

Endpoint for the most recent version of the API is `http://vocadb.net/api/`

The API supports XML and JSON. The response format is determined by the HTTP "Accept" header.

## Commonly used parameters
  * lang: content language preference (possible values are Default, Japanese, Romaji, English).
  * start: first entry index, starting from 0 (optional, defaults to 0)
  * maxEntries: number of entries to return (max. 10) (optional, defaults to 10).
  * getTotalCount: whether total number of entries matching the filter should be returned. This causes some extra overhead, so specify this as false if you don't need it.
  * nameMatchMode: mode for matching names. Possible values are Auto, Partial, Exact, StartsWith, Words (optional, defaults to StartsWith). [See the blog for more info](http://blog.vocadb.net/vocadb-search/).

Some queries allow you to filter which components are to be included. By default none of the optional components are included. You can specify the optional components with the "fields" parameter. This parameter contains a list of comma-separated field names, for example `/api/songs/1?fields=artists,names`. It's preferable to only include the components that you need, as this can make the query a lot faster, and also reduces the data transfer need.

See the [API description](http://vocadb.net/apiHelp).

## Cross-domain support
For cross-domain requests, all endpoints accept "callback" parameter for [JSONP](http://en.wikipedia.org/wiki/JSONP) calls. We have the capability to support [CORS (Cross-origin resource sharing)](http://en.wikipedia.org/wiki/Cross-origin_resource_sharing), but for now our CORS support is in beta and thus allowed only for certain API calls. For now we encourage you to use JSONP for GET requests. POST requests require the use of CORS.

# API usage rules
Using the VocaDB is free, regardless of your purpose. However, we ask that if you're making a large number of requests to our API you'd consider the strain you're causing on the server, as well as the time and effort spent by those people who maintain the database. Therefore, please consider caching the responses on your side so that you don't need to request the same data repeatedly. It would also be nice if you could use a custom user agent string so that we can easily identify the source of traffic. Finally, you could consider mentioning on your site that you're getting the information from our site. Excessive number of queries (thousands per day) without a prior permission will be considered a denial of service attack and may cause your IP to be banned from using the API.

# Names and translations
All artists, albums and songs may have a number of names in different languages. Currently there are 4 language options: Non-English (Japanese in the API), Romaji, English and Unspecified. Aliases are Unspecified language, generally entries have at most 1 name for each of the other languages, representing translations of the primary display name.

When you request entries from the API, by default only the primary display name in the default language (in the `DefaultName` field) and the language option of that name (in the `DefaultLanguage` field) for that entry are returned. If you specify a content language using the "lang" query parameter, the localized name for that language will be provided in the `LocalizedName` field. A comma-separated list of the other names is provided in the `AdditionalNames` field. This should be enough for most cases, so you don't need to request the full list of names (the `Names` optional field). Usually you only need to request the full list of names if you need language options for each name.

This is different for child entities though. At the moment, the translated primary display name for the child entities will be in the `Name` field. If no content language is specified, this is the name in the default language.

For more information about the names and translations on VocaDB, see the [blog entry](http://blog.vocadb.net/names-and-translations-on-vocadb/).
