
![](http://vocaloid.eu/vocadb/Architecture.png?refresh2=true)

# Overview
Since VocaDB is a web application, the architecture can be divided into 2 main layers: client and server. Server can further be divided into 2 sub-layers: the frontend/UI layer and backend layer.

Client is based on the model-view-viewmodel (MVVM) pattern that is used by [knockout.js](http://knockoutjs.com/). Server's frontend layer is based on the model-view-controller (MVC) pattern while the backend uses mainly repository pattern.

Note about the diagram: layers may be skipped whenever it's justified and doesn't prevent testability. For example, a controller may call the database repositories directly if the query doesn't need to be reused elsewhere.

The code is organized into two main projects: VocaDb.Web contains everything related to the frontend, that is client side code and server frontend (mostly ASP.NET MVC views and controllers). VocaDb.Model contains the server backend and domain objects (that are persisted in the SQL database). Additionally, there's a project for unit tests and an adaptation library for [UtaiteDB](http://utaitedb.net/) branding.

# Client
Consists of everything executed client side (in the web browser). Most of the client side code is written in [TypeScript](http://www.typescriptlang.org/), with some of the older parts in plain JavaScript.

## Models
Classes with some reusable programming logic, not related to any specific view. On client side this is mostly enumerations and manager classes such as ResourcesManager.

## Datacontracts
Datacontracts are data transfer objects (DTOs). Generally they are domain objects returned from the server through the web API. These are all fully serializable interfaces with no programming logic. 

For example, SongContract.ts, UserContract.ts.

## Repositories
Usually these call the web APIs, returning or posting datacontracts to/from the server.

For example, SongRepository.ts, AlbumRepository.ts.

## Viewmodels
Based on knockout.js model-view-viewmodel-pattern, these are the classes with UI-related logic on the client side. Usually theres at least one viewmodel per view, but viewmodels may contain other partial viewmodels. Viewmodels load datacontracts from the server through repositories.

For example, SongEditViewModel.ts, SongDetailsViewModel.ts, AlbumDetailsViewModel.ts.

# Server (frontend)
Frontend (user interface) -related things on the server side. Mostly in VocaDb.Web project. Server side code is all written in C#, based on the ASP.NET MVC framework (version 5.2).

## Views
Almost all views on VocaDB are using ASP.NET MVC Razor and are thus processed server-side. Views can bind to both client-side (knockout) and server-side (.NET) viewmodels. 

For example, Song/Details.cshtml, Album/Details.cshtml.

## Controllers
ASP.NET MVC controllers, for handling HTTP requests.

These manage domain objects through server-side services. In simple cases, when the logic does not need to be reused by other controllers, controllers may bypass the services and call the database abstraction layer directly. 

Controllers pass either datacontracts or viewmodels to views. In simple cases datacontracts (or even plain domain objects) are enough, but if the view needs some additional view-specific information such as user permissions then viewmodels are returned.

For example, SongController.cs, AlbumController.cs.

## Viewmodels
View-specific classes with simple programming logic. Returned by the controller when there is some additional information or logic that needs to be passed to the view.

For example, SongDetailsViewModel.cs, SongEditViewModel.cs.

## Web APIs
ASP.NET MVC Web API controllers handle mostly JSON requests. These are called by the client-side repositories, and similar to MVC controllers usually they call services. Unlike MVC controllers though, Web APIs always return  datacontracts, because the objects need to be serializable.

For example, SongApiController.cs, AlbumApiController.cs.

# Server (backend)
Code not directly related to the user interface. Mostly in VocaDb.Model project. This is also written in C#, but contains no references to ASP.NET MVC.

## Services
With database-related logic, reusable by multiple controllers (MVC and Web API). Generally these manage domain objects and call the database through the database abstraction layer. 

Services generally pass datacontracts to the controller, but in simple cases they may return plain domain objects as well, when those domain objects are serializable or they don't need to be serialized.

There are still some of the older service classes with direct references to NHibernate. These are being converted to the abstracted pattern. Also note that the renaming of these classes needs to be performed. 

For example: SongQueries.cs, AlbumQueries.cs.

## Domain objects
Classes that are mostly persisted in the database. May contain programming logic, but usually only related to that particular domain object. Inter-object logic is all in the services or controllers.

For example: Song.cs, Album.cs.

## Datacontracts
Serializable, simplified representations of the domain objects. These contain very minimal programming logic. Most of the time they are [Plain Old C# Objects](https://en.wikipedia.org/wiki/Plain_old_CLR_object) (POCOs) with accessors only. Datacontracts serve two purposes: 1) they are fully serializable, meaning they can be sent over the web API as JSON (or XML), and 2) they make sure all lazy properties are properly initialized since the database session needs to be active whenever any lazy properties are accessed (VocaDB doesn't use session per request pattern with ambient sessions).

## Repositories
Provides abstracted interface to the database so that the service layer isn't actually tied to the database. Allows testing most of the programming logic without involving the real SQL database. The common abstraction layer which is enough for most cases provides basic CRUD operations and a LINQ interface for querying the database.

For example: IRepository, implemented by NHibernateRepository.cs.