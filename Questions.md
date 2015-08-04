# Web-Api BookService App

## Part 1
    1. What's the different in the routing between this application and the previous application?

The app talks with the server through AJAX to get a JSON response.

    2. Which region did you select for hosting your application? 

WebApi???

## Part 2
    1. What are the names of your controller methods? 

AuthorsController, BooksController

    2. How many tables will your database contain? 

2 databases

    3. What model types did you create, and what do they store? 
Author, Book, and BookServiceContext

## Part 3
    1. What class handles seeding the database?

The Configuration class which contains the Seed method.

    2. What method do you use to add an initial data?

The Seed method.

    3. How do you make sure you don't add the data twice?

AddorUpdate

## Part 4   
    1. Describe how you display SQL queries in the debug console.

Add the following code to the Context class: this.Database.Log = s => System.Diagnostics.Debug.WriteLine(s);

    2. What method controls if related entities are loaded?

The Include method for Eager loading.

    3. What columns are used to create relationships between tables?

The ID columns.

    4. How does Entity Framework map key relationships? What are the Model object properties?

navigation entities

    5. What problems are caused by Circular References?  

A circular object graph is created which creates a problem when serializing the models. An error is thrown with the JSON and XML formatter.

## Part 5
    1. What does a SELECT statement do?

    2. What does the Reference() method do?

    3. What does the Include() method do?

## Part 6
    1. What does install-package do?

It adds the Knockout files to the Scripts folder.

    2. What is knockout.js?

In Knockout, the observable class enables data-binding. When the contents of an observable change, the observable notifies all of the data-bound controls, so they can update themselves. (The observableArray class is the array version of observable.)
    
   3. What is a view model?

The view model is a JavaScript object that holds the models. The view model is a code abstraction of the UI. It has no knowledge of the HTML representation. Instead, it represents abstract features of the view, such as "a list of books".

## Part 7
    1. What attribute makes one way data binding?



    2. What attribute creates a list of elements?



    3. What URL does the javascript use to load the data from the server? What method is called in your server code?


api/books is called to load the data. GET method


## Part 8
    1. What ko function manages the details binding?



    2. How does the code know whether or not to display details?



    3. When does the application load the book details? What action triggers the loading?


   