:toc:
toc::[]

= OASP UI

+OASP UI+ provides components which will make your application more responsive. The module contains such elements as +oaspGrid+ which helps you in creating layout of your dialogs' templates, +buttonBar+ which is a widget for grouping control buttons in a bar, +modal+ which supports you in implementing modal dialogs and +spinner+ for handling long running tasks. 

TODO

== Modal Dialog

The Modal plugin is a dialog box/popup window that is displayed overlapping the rest of the elements of the DOM. We are able to modify the behavior of the Modal using what in Angular2 are called "inputs". 

=== Step 1: Set up the inputs
It is needed to create some variables into the TypeScript file to be sent to our Modal component. This variables will host the needed information about the modal's formatting. They will define, for example, the title of the window.

[source,javascript]
----
public title:string;
----

Then, on the component's HTML template, those variables will be injected to the `modal-dialog` component as follows:
[source,html]
----
<modal-dialog class="modal-dialog" 
   [titleInput]="title"
   [+ inputs...]="[...]">
   //content of modal
</modal-dialog>
----

The attribute `[titleInput]` will match a variable in the Modal's TypeScript file, which will be defined as an Input variable and will receive automatically the parent or caller component's `public title:String` 's value.

[source,javascript]
----
@Input('titleInput') header:Object;
----

=== Step 1: How to use `modal-dialog` component

Taking into account that this component may have several usages, it is needed to make it flexible whether to be used for hosting alert style messages or even more components, self-developed or not, to perform some actions over data or DOM elements. Angular2 allows us by using the `<ng-content>` tag. It will be introduced into `modal-dialog.component.html` file as follows:

[source,html]
----
<!--modalComponent-->
<div class="modal-dialog">
  <div class="modal-content">
    <div class="modal-header">
      <h3 class="modal-title">{{title}}</h3>
    </div>
    <div class="modal-body">
      <ng-content></ng-content>
    </div>
  </div>
</div>
<!--/modalComponent-->
----

Then, `<ng-content>` will "show" any html-ng2 code we decided to write inside `parent.component.html` at the moment Modal is being called, even more self-created components with their own inputs, angular2 directives, and so on:
[source,html]
----
<!--parentComponent-->
<modal-dialog class="modal-dialog" 
   [titleInput]="title"
   [+ inputs...]="[...]">
   <grid-table
      [headers] = "headers"
      [attributeNames] = "attributeNames"
      [dataInput] = "_commands"
      (objSelected) = "clickedRow($event)">
  </grid-table>
</modal-dialog>
<!--/parentComponent-->
----

As it happens with hosting components in Angular2, we may think it could be necessary to import directives form every selector/component inside of `<ng-content>`, but it is not. The `modal-dialog` component will be a sort of view host, so we are able to introduce as much HTML-ng2 code as we want, and we won't need to add anything to `modal-dialog.component.ts`.

=== Result

image::images/oasp-ui-modal-dialog.png[scaledHeight=80%,scaledwidth=80%]


//TODO add how to use the OASP modal dialog <modal-dialog>