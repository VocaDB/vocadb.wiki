# Terms
* Path: URL without the query, for example /api/albums
* Query: Query parameters in the URL, for example ?name=Miku

# Routes
* Resource names are plural, for example /api/albums
* Names with multiple words use pascalCase, for example /api/releaseEventSeries and /api/users/profileComments
* Generally as stateless as possible, with the exception of logged in user, for example /api/users/current
* Resources are primarily identified by their unique ID which is an integer. However, child resources might be identified by multiple components of the path. For example, /api/users/{id}/ratedSongs/{songId} identifies user's rating for a specific song (the identifier consists of user ID and song ID).

# Verbs
## GET
* For reading a resource.
* Safe and idempotent (does not modify data).
* No body, all parameters in query.
* For example GET /api/songs?query=Miku, GET /api/songs/3939/comments

## POST
* For creating or updating a resource when the URL is points to a collection or parent resource. Most commonly used for creating.
* Content in the body, even if just a single parameter.
* Query parameters may be used to control the resource to be updated.
* For example POST /api/tags, POST /api/users/{id}/profileComments

## PUT
* PUT is for creating or updating (replacing) a resource when the URL identifies the resource to be created/updated. Most commonly used for updating.
* Generally replaces the whole resource. PATCH will be used for partial updates. Collections can be filtered using query parameters.
* TODO

## DELETE
* For deleting resources.
* For example DELETE /api/artists/{artistId}, DELETE /api/users/{id}/profileComments/{commentId}

## PATCH
* For partial updates. Currently not used.