# Routes
* Use pascalCase, for example /api/releaseEventSeries and /api/users/profileComments
* Generally as stateless as possible, with the exception of logged in user, for example /api/users/current

# Verbs
## GET
* GET is for reading a resource.
* Safe and idempotent (does not modify data).
* No body, all parameters in URL.
* For example GET /api/songs?query=Miku

## POST
* POST is for creating or updating resources when the URL is points to a collection.
* Content in body, even if just a single parameter.
* URL parameters may be used to control the resource to be updated.
* For example POST /api/tags, POST /api/users/{id}/profileComments

## PUT
* PUT is for creating or updating when the URL has the ID of the entity to be created/updated.
* TODO

## DELETE
* For deleting resources.
* For example DELETE /api/artists/{artistId}, DELETE /api/users/{id}/profileComments/{commentId}