# Welcome to the cifojava2022-2 wiki!

## Topics to explore:

* **SDK** Java 16
* IDE: IntellJ Idea
* GitHub.com
  * Commit-Push
  * Pull-request
  * Branches
* [Loose](https://media.geeksforgeeks.org/wp-content/uploads/Untitled-28.png)-[Coupling](https://i0.wp.com/dailyfintech.com/wp-content/uploads/2017/02/coupling-sketches-cropped-1.png?resize=695%2C466&ssl=1) - [Microservices](https://s7280.pcdn.co/wp-content/uploads/2021/03/key-18-1024x550.png) (and Nanoservices) - [DDD](https://en.wikipedia.org/wiki/Domain-driven_design) (Domain-desing driven) - [Clean](https://blog.cleancoder.com/uncle-bob/images/2012-08-13-the-clean-architecture/CleanArchitecture.jpg) [Code](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html) [summary](https://gist.github.com/wojteklu/73c6914cc446146b8b533c0988cf8d29)
* **MVC** pattern
* `Static` and non-static methods
* `@Entity` class and non-`@Entity` class
* **Composition** and **inherence** relationships 
* **Wrappers**: Integer, Double and `Valueof`
* new Scanner(_input_)
* Work on domains **DDD**: frontcontroller, controller, service, utils, view and model
* Unitary test (add test domain)
* **Hashmap**
* Random class and String opertions

#  Versions
## V0.0 : MyWorld Create Project and Planning

### Goal and Description
We are creating a Java SE project with three classes and five operations to manage a Credit Card.

## V0.1 : Basic Project MVC and Domains

### Goal

From a very basic three-classes project we transform this release (through intense refactoring) into an MVC pattern with packages, domains, and tests.

### Description

MyWorld is a console application that manages the main five operations of user-card composition classes: create a user, make a transfer within cards, make a deposit, change the card pin and make a loan.

## V1.0 : PaypalCampus (login/user/admin/credit/debit/order)

### Goal
This major release will grow the project MyWorld in complexity and volume. It will have more classes, thus the Model will grow. And more relationships, the composition will be more elaborated and inherence will be presented.

### Description
PayPalCampus is an enterprise console application that manages the main operations on a University Campus performed by: teachers, students, and admin staff. All campus' members will have a PayPal-style card and they will operate with it around the campus: restaurants, book shops, etc.

## V2.0 : PaypalCampusDB (Maven and DB SQL)