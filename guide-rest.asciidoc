=== Introduction
REST operations allow us to manage data sent from/to the server. Using them we are able to, for instance, retrieve a list of objects, edit several values of some of them, and send them back to persist their updated value. 

The goal of this guide is to show how REST operations to Oasp4j server-side are being performed in Angular 2. This framework has already implemented a very useful package for HTTP operations (`@angular/http`) and it provides operations such as GET, POST and DELETE.

Http calls in Angular 2 by default return observables through RxJS, whereas $http in Angular 1.x returns promises. Those observables will can be mapped to be interpreted as e.g. JSON (using function `map()`) and we'll can inspect the retrieve data using function `subscribe()`.

==== Where to use them?
In the project tree, we need to have some files dedicated to operations with the server. One of Angular 2 "key players" is the Service. Service files will perform operations underneath view Components. In order to distinguish Services for REST operations and Services with other purposes, a naming convention will be followed: `[..].service.rest.ts` , `[..].service.ts`.



=== Configuration
It is necessary to follow 2 steps to use REST operations in Angular 2. First, we need to import the package from @angular, then inject it to the class through the constructor of the service (that is why .

At `any.service.rest.ts`:
[source,javascript]
----
import {Http} from '@angular/http'

export class AnyServiceRest {
   constructor(private http:Http){}
}
----
Injecting a provider in the constructor of the class as `private` will create automatically an own variable callable through `this`. 



=== BusinessOperations

REST Operations will need paths to be performed. Those paths will refer to server operations and will be defined as a URL like, for example, 
[source,javascript]
'http://server.service.rest/getTables'

Being so specific, it seems at least convenient to store those string values into an object, so we can use them calling a simplified function or public method. In that case, we use a file for paths which we called `BusinessOperations.ts`, and it could look like

[source,javascript]
----
export class BusinessOperations {

   private serverPath = 'http:serverpath/sample-server/'
   private tablemgn = this.serverPath + 'service/rest/tablemanagement/v1/'

   //GET methods
   public tableGET = this.tablemgn + 'table/'

   //POST methods
   public tableSearchPOST = this.tablemgn + 'table/search/'

   constructor(){}

}
----

That would allow us to perform http requests to correspondent paths easier and making it more intuitive, just by calling something like that:
[source,javascript]
----
BO:BusinessOperations = new BusinessOperations()

sampleFunction(){
   console.log(this.BO.tableGET) // 'http:serverpath/sample-server/service/rest/tablemanagement/v1/table/'
}
----



=== Usage

REST operations will be located inside of functions of the `AnyServiceRest` class as follows.
[source,javascript]
----
import {Http, Headers, Response} from '@angular/http'
import {Injectable} from '@angular/core'

@Injectable
export class AnyServiceRest {

   BO:BusinessOperations = new BusinessOperations();
   constructor(private http:Http){}
   
   getTablesREST(){
      this.http.get(this.BO.tableGET)
               .map(response => {
                  response.json()
               })
               .subscribe(data => {
                  //anything you want to do with retrieved data
               })
   }

   postTablesREST(tableId){
      let myHeaders = new Headers()
      myHeaders.append('Content-Type', 'application/json')
      params = {
         pagination: {
            page: 1,
            size: 4,
            total: true
         }
      }
      this.http.get(this.BO.tableSearchPOST, params, {headers: myHeaders})
               .map(response => {
                  response.json()
               })
               .subscribe(data => {
                  //anything you want to do with retrieved data
               })
   }
}
----

In this case, we have two REST operations to get a list of "Tables". We specify the method of the http call by calling one of its attributes (*GET* and *POST*). GET's syntax does not require any other parameter than the path the http call must follow. Later, we map the response to be a JSON file, and finally we subscribe to the http call and manage the retrieve data as we please. 

POST method has a slightly different way to be called. It will need two more parameters: the data we want to send and the HTTP headers. Fortunately, we can use Angular2's Headers class to attach proper values. Let's see an example of a POST http call that will use a JSON object as params. 

This operation will retrieve a paginated list of "Tables". We will specify which page we want to retrieve (`params.pagination.page`) and how many objects at max. must this list contain (`params.pagination.size`).



=== Subscribe from "outside"

As http calls' return type is Observable by default, we can subscribe to a function located in a Component that calls a `ServiceRest`'s method. Let's see an example where we have a `AnyComponent` class that has a sort of listener called "buttonClicked" that will call a function from its rest service `AnyServiceRest` that performs a http call and returns an Observable. The listener method will be able to subscribe from itself to the rest service function.

Having this distribution of Project's files:

[source]
----
    └── app       
        (...)
        ├── models
            └── table
                ├── table.model.ts
        ├── anycomponent
            └── view
                ├── any.component.html  
                ├── any.component.ts 
            └── service
                ├── any.service.rest.ts
        (...)
----


Given a `AnyComponent` like:

[source,javascript]
----
import {Component} from '@angular/core'
import {AnyServiceRest} from '../service/any.service.rest'
import {Table} from '../../models/table/table.model'

@Component({
   selector: 'any-comp',
   templateUrl: 'app/anycomponent/view/any.component.html',
   providers: [AnyServiceRest]
})

export class AnyComponent {
   
   myTables:Table[]
   constructor(private anyRest:AnyComponentRest){
      this.myTables = new myTables[]
   }
   
   //listener
   buttonClicked(){
      this.anyRest.getTablesREST().subscribe(data => {
         this.myTables = data
      })
   }
}
----

Using this outer subscribe would allow us to directly use the response from the http call, even on the component's template. Let's imagine that `myTables` is the data provider for a table of objects Table:

[source,html]
----
<table id="tablesCRUD">
   <tbody>
      <tr *ngFor="let table of myTables">
         <td>
            {{ table.state }}
         </td>
      </tr>
   </tbody>
</table>
----
