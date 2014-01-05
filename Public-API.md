# Overview

VocaDB provides a public API for accessing artist, album and song information. All API endpoints support both XML and JSON. The first version of the API will be provided "on demand" meaning it will be mostly developed based on requests by parties who have need for such an API. Version 2 will be more strictly REST-oriented, and be based on ASP.NET MVC Web API.

# API usage
Using the VocaDB is free, regardless of your purpose. However, we ask that if you're making a large number of requests to our API you'd consider the strain you're causing on the server, as well as the time and effort spent by those people who maintain the database. Therefore, please consider caching the responses on your side so that you don't need to request the same data repeatedly. It would also be nice if you could use a custom user agent string so that we can easily identify the source of traffic. Finally, you could consider mentioning on your site that you're getting the information from our site. Excessive number of queries (thousands per day) without a prior permission will be considered a denial of service attack and may cause your IP to be banned from using the API.

# API calls
* [Version 2](Public-API-version-2) (current)
* [Version 1](Public-API-version-1) (obsoleted)
