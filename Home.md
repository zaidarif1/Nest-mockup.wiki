Welcome to the Nest-mockup wiki!

## API calls using Nest.js

### Introduction
There are two main parts of a nest app, controllers and providers, which then make up modules, it greatly helps with the structuring of the application. Controllers are responsible for handling incoming requests and sending responses to them. Providers host main logic of the app and they can be injected into different parts of the app.

### Making APIs
Nest.js Provides with multiple decorators. For Controllers it provides the @Controller() decorator and with different API methods decorators such as @Get(), @Post(), Patch() etc. You can pass the route that needs to matched inside the decorators.

## Connection to MySQL

### Set Up

You first need to set up your MySQL database and then you need to install the typeorm library from npm/yarn. You then need to to do the set up as shown in the file src/app.module.ts to connect your database to your nest app.

### Define and Use Entities

Define different entities and their schemas that will be used in your database as shown in the files in the folder **TypeOrm** using decorators provided by typeorm library. In the service you also need to import the entities that you are using and Inject those repositories so you can later use typeorm functions on them..

### Using Stored Procedures

Define the stored procedures in MySQL workbench. In nest.js, you can call the query function of typeorm to write sequel queries and to call stored procedures.

## Authentication and User Login



## Authorization

## Google and Facebook login