# Routes
* Resources are plural, for example /api/albums
* Multiple word names use pascalCase, for example /api/releaseEventSeries and /api/users/profileComments
* Generally as stateless as possible, with the exception of logged in user, for example /api/users/current

# Verbs
## GET
* GET is for reading a resource.
* Safe and idempotent (does not modify data).
* No body, all parameters in query.
* For example GET /api/songs?query=Miku

## POST
* POST is for creating or updating resources when the URL is points to a collection or parent resource. Most commonly used for creating.
* Content in body, even if just a single parameter.
* Query parameters may be used to control the resource to be updated.
* For example POST /api/tags, POST /api/users/{id}/profileComments

## PUT
* PUT is for creating or updating a resource when the URL identifies the resource to be created/updated. Most commonly used for updating/replacing.
* TODO

## DELETE
* For deleting resources.
* For example DELETE /api/artists/{artistId}, DELETE /api/users/{id}/profileComments/{commentId}