
![](http://vocaloid.eu/vocadb/Architecture.png)

# Client
Everything executed client side (in the web browser). Most of the client side code is written in TypeScript.

## Models
Classes with some reusable programming logic, not related to any specific view. On client side this is mostly enumerations and manager classes such as ResourcesManager.

## Datacontracts
Domain objects returned from the server through the web API. These are all interfaces with no programming logic. 

For example, SongContract, UserContract.

## Repositories
Usually these call the web APIs, returning or posting datacontracts to/from the server.

For example, SongRepository, AlbumRepository.

## Viewmodels
Based on knockout.js model-view-viewmodel-pattern (MVVM), these are the classes with UI-related logic on the client side. Usually theres at least one viewmodel per view, but viewmodels may contain other partial viewmodels. Viewmodels load datacontracts from the server through repositories.

For example, SongEditViewModel.ts, SongDetailsViewModel.ts, AlbumDetailsViewModel.ts.

# Server (frontend)
Frontend (user interface) -related things on the server side. Server side code is all written in C#, based on the ASP.NET MVC framework.

## Views
Almost all views on VocaDB are using ASP.NET MVC Razor and are thus processed server-side. Views can bind to both client-side (knockout) and server-side (.NET) viewmodels. 

For example, Song/Details.cshtml, Album/Details.cshtml.

## Controllers
ASP.NET MVC controllers, for handling HTTP requests.

These manage domain objects through server-side repositories. In simple cases, when the logic does not need to be reused by other controllers, controllers may bypass the repositories and call the database abstraction layer directly. 

Controllers pass either datacontracts or viewmodels to views. In simple cases datacontracts (or even plain domain objects) are enough, but if the view needs some additional view-specific information such as user permissions then viewmodels are returned.

For example, SongController.cs, AlbumController.cs.

## Viewmodels
View-specific classes with simple programming logic. Returned by the controller when there is some additional information or logic that needs to be passed to the view.

For example, SongDetailsViewModel.cs, SongEditViewModel.cs.

## Web APIs
ASP.NET MVC Web API controllers handle mostly JSON requests. These are called by the client-side repositories, and similar to MVC controllers usually they call repositories. Unlike MVC repositories though, Web APIs always return  datacontracts, because the object needs to be serializable.

For example, SongApiController.cs, AlbumApiController.cs.

# Server side (backend)
Code not directly related to the user interface. This is also written in C#, but contains no references to ASP.NET MVC.