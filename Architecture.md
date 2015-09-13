
![](http://vocaloid.eu/vocadb/Architecture.png)

# Client
Explanation: everything executed client side (browser).

## Models
Classes with programming logic. On client side this is mostly enumerations and manager classes such as ResourcesManager.

## Datacontracts
Domain objects returned from the server through the web API. These are all interfaces, no programming logic. For example SongContract, UserContract.

## Repositories
Usually these call the web APIs, returning or posting datacontracts to/from the server.

## Viewmodels
Based on knockout.js model-view-viewmodel-pattern, these are the classes with UI-related logic on the client side. Usually theres at least one viewmodel per view, but viewmodels may contain other partial viewmodels. Viewmodels load datacontracts from the server through repositories.