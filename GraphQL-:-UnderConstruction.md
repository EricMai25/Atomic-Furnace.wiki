## Introduction to GraphQL
> Killing of REST API

**What is GraphQL**
```diff
Query language for Api 
Lets client ask for direct data
A way to query API
GraphQL describes your database
Example: 
 {
  Patients{                                   // list of patients  with id firstname and lastname
   id
   firstname
   lastname
   appointments{
     date_schedule                           //Can go deeper.
}

 }
}
Allows for specific data without all the mess

How do we know whats in the database


```
**GraphQL on the server**
```diff
Server libraries 
Express Graphql
   graphql built in 
   alot of handson control
Apollo Graphql
 
Steps:
Expose graphql endpoints

Schema
graphical: true
context:{
  models,
}


```
**GraphQL with React**
```diff
```