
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

# Server (frontend)
Frontend (user interface) -related things on the server side.

## Views
Almost all views on VocaDB are using ASP.NET MVC Razor and are thus processed server-side. Views can bind to both client-side (knockout) and server-side (.NET) viewmodels. 

## Controllers
ASP.NET MVC controllers, for handling HTTP requests.

These manage domain objects through server-side repositories. In simple cases, when the logic does not need to be reused by other controllers, controllers may bypass the repositories and call the database abstraction layer directly. 

Controllers pass either datacontracts or viewmodels to views. In simple cases datacontracts (or even plain domain objects) are enough, but if the view needs some additional view-specific information such as user permissions then viewmodels are returned.

## Viewmodels
View-specific classes with simple programming logic. Returned by the controller when there is some additional information or logic that needs to be passed to the view.

## Web APIs
ASP.NET MVC Web API controllers handle mostly JSON requests. These are called by the client-side repositories, and similar to MVC controllers usually they call repositories. Unlike MVC repositories though, Web APIs always return  datacontracts, because the object needs to be serializable.