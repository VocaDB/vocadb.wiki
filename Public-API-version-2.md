# See also
  * [API overview](Public-API)
  * [API documentation](http://vocadb.net/apiHelp)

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

# Names and translations
All artists, albums and songs may have a number of names in different languages. Currently there are 4 language options: Non-English (Japanese in the API), Romaji, English and Unspecified. Aliases are Unspecified language, generally entries have at most 1 name for each of the other languages, representing translations of the primary display name.

When you request entries from the API, by default only the primary display name in the default language (in the `DefaultName` field) and the language option of that name (in the `DefaultLanguage` field) for that entry are returned. If you specify a content language using the "lang" query parameter, the localized name for that language will be provided in the `LocalizedName` field. A comma-separated list of the other names is provided in the `AdditionalNames` field. This should be enough for most cases, so you don't need to request the full list of names (the `Names` optional field). Usually you only need to request the full list of names if you need language options for each name.

This is different for child entities though. At the moment, the translated primary display name for the child entities will be in the `Name` field. If no content language is specified, this is the name in the default language.

For more information about the names and translations on VocaDB, see the [blog entry](http://blog.vocadb.net/names-and-translations-on-vocadb/).