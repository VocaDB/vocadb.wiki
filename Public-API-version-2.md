# See also
  * [API overview](Public-API)

# Common API usage
Endpoint for the most recent version of the API is `http://vocadb.net/api/`

The API supports XML and JSON. The response format is determined by the HTTP "Accept" header.

All endpoints accept "callback" parameter for JSONP calls and "lang" parameter for content language preference (possible values are Default, Japanese, Romaji, English).

Additionally, the following parameters are commonly used:
  * start: first entry index, starting from 0 (optional, defaults to 0)
  * maxEntries: number of entries to return (max. 10) (optional, defaults to 10).
  * getTotalCount: whether total number of entries matching the filter should be returned. This causes some extra overhead, so specify this as false if you don't need it.
  * nameMatchMode: mode for matching names. Possible values are Auto, Partial, Exact, StartsWith, Words (optional, defaults to StartsWith). [See the blog for more info](http://blog.vocadb.net/vocadb-search/).

Some queries allow you to filter which components are to be included. By default none of the optional components are included. You can specify the optional components with the "fields" parameter. This parameter contains a list of comma-separated field names, for example `/api/songs/1?fields=artists,names`. It's preferable to only include the components that you need, as this can make the query a lot faster, and also reduces the data transfer need.

# API responses
Generally listings return only partial data while querying a single entry by ID returns full contents. For translations, the current convention is to return all names (including translations and aliases) for root entities (the entities being queried), and only one name (determined by the lang parameter) for child entities.

For example, when querying albums, all names will be included for the album itself, but linked artists will only include one name, and no translations or aliases.

# Songs
## Query single song by ID
Endpoint: `/api/songs/{id}`

Example: http://vocadb.net/api/songs/121

Optional fields: albums, artists, names, pvs, tags, thumbUrl, webLinks

## Query single song by PV
Endpoint: `/api/songs?pvService={service}&pvId={pvid}`

Example: http://vocadb.net/api/songs?pvId=sm19923781&pvService=NicoNicoDouga

Optional fields: albums, artists, names, pvs, tags, thumbUrl, webLinks

Other parameters:
* pvservice (required): PV service. Possible values are NicoNicoDouga, Youtube, SoundCloud, Vimeo, Piapro and Bilibili.
* pvid (required): PV ID, format varies by service. For example, for NicoNicoDouga, this is the "sm" ID.