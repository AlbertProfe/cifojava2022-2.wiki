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

#  Versions
## V0.0 : Basic Project MVC and Domains

* [version 0.0](https://github.com/AlbertProfe/cifojava2022-2/tree/7c2992ef72461d7f91f88b9a223e88cf7880d847): basic project approach, just 3 classes, **main**, and **user-card**
* [version 0.1](https://github.com/AlbertProfe/cifojava2022-2/tree/02258160d1c9db1556dc2033b7fcca1c5dbe0a17): implement four **features**: createUser, changePin, transfer, deposit
* [version 0.2](https://github.com/AlbertProfe/cifojava2022-2/tree/c90ffbe3af4d7e172f0722f1a537e735c13a9716): refactor project to **mvc**: create **packages**, classes, refactor code and methods from Main class to frontController, controller, model, service and utils domains and classes. 
* [version 0.3](https://github.com/AlbertProfe/cifojava2022-2/tree/5e6fb80b90cd16ec2e7f9ce0d4e2b9d1ef1fa0ee): add **test domain**: createFakeUsers, printUsers
* [ version 0.4](https://github.com/AlbertProfe/cifojava2022-2/tree/c78019c38eec17d465d5dd48cde862ef337de951): a: add **unitary tests**: testChangePin, testTransfer, testTransferCompleteProcess and deposit (to-do)
* version 0.5: refactor io to view
  * version 0.5.1: refactor io to view (to send data, we package them into hashmap), createUser
  * version 0.5.2: refactor test (work with a fake ArrayList of fake users)
  * [version 0.5.3](https://github.com/AlbertProfe/cifojava2022-2/tree/476cb788c9b73e9a82f43066b5fd35428d9a514c): code response createUser
  * [version 0.5.4](https://github.com/AlbertProfe/cifojava2022-2/tree/1675cd68a5c50796076b752ef0a4262038735e93): refactor createUser (io, front, controller, test) and code response
  * [version 0.5.5](https://github.com/AlbertProfe/cifojava2022-2/tree/55c701f0daee657305f52ca86bb7d1ffe233a4a0): refactor changePin (io, front, controller, test) and code response
  * [version 0.5.5](https://github.com/AlbertProfe/cifojava2022-2/tree/a3749d49f5dc660434a8c3910bf5569d058e6ec9): changePin - add to controller and IOView *fakeUsers* for having fake users in release
  * [version 0.5.6](https://github.com/AlbertProfe/cifojava2022-2/tree/41bbe80bf11108a5ff3a718f78b5795a51a85670): refactor transfer (io, front, controller, test **debbug error**) and code response
    * `UserController.createFakeUsers();` is needed in test, we move this line before the `while(true)` loop.
    * We test just transfer from View (*comment all the other test*)
  * [version 0.5.6](https://github.com/AlbertProfe/cifojava2022-2/tree/050acb0179c092c6bed95248c93cd681022e0ab8): refactor transfer (io, front, controller, test) and code response
  * [version 0.5.7](https://github.com/AlbertProfe/cifojava2022-2/tree/ad9596e4a0c41f28cc1be16562ce1a85bb637c45): refactor deposit (io, front, controller, test) and code response
* ~~version 0.6: refactor users; it is better to work with object user-card return instead of position within users-ArrayList to get/set user-card from/to array~~
 * [version 0.6](https://github.com/AlbertProfe/cifojava2022-2/tree/6d29482a4073c1ff6d1e92ca3b5f581c18982fc3) : release (minor changes)
* version 0.7: *add new feature **loan** and tested* **PAC2**
* version 0.8: ~~languages (hashmap)~~

## V1.0 : PaypalCampus (login/user/admin/credit/debit/order)

* version 1.0: credit and debit card
  * Preliminary works **Planning Sprint**
    * [UML draft](https://drive.google.com/file/d/1ox2xKVqbqqU__qj0XnNJYKMPlbpWP6Iu/view?usp=sharing) : UML with debit and credit classes and MVC
    * [debit/credit draft objects](https://slack-files.com/T0392ANNZV5-F03CPQC6RSB-2b21f52655) : manage purchases with credit/debit card byCard, byMonth, byDate witth HashMaps
    * [mockUp](https://docs.google.com/document/d/1a6eh-g6DeGKTviDtMQRWOC1IPC7YgUxsWO6aNlBRQig/edit?usp=sharing) : mockup console options paypalCampus
    * Composition : 
      * users<**User**> (Users is List)
      * User has **cards** (cards is List)
      * cards<String, **Card**> (String : cardNumber)
      * Card has orders <String, List> (String : byMonthYear, orders is HashMap, List<**Order**>)
      * Order is Class
    * [objects: user - card - order](https://drive.google.com/file/d/1_THutLsRD-q4ZT8vYCT_c3_kn9CQSU82/view?usp=sharing) 
    * new classes: order and login
    * new controllers
    * new menus
    * new IO
    * inherence families : user and card
  * [version 1.0.1](https://github.com/AlbertProfe/cifojava2022-2/tree/f01d43eda4f39d6777f15a7dfb45f8316a58ffa8): debit and credit card and CardTest `debit` and `credit`
  * [version 1.0.2](https://github.com/AlbertProfe/cifojava2022-2/tree/cardsHashMap) : **branch cardsHashMap** to code a _scheme-tentative_ User-Cards-Orders-Order `createUser`  
  * [version 1.0.3](https://github.com/AlbertProfe/cifojava2022-2/tree/bfdbd6d638bf5c775f17632af17e9545de75cd59) : **branch cardsHashMap** to code a _scheme-tentative_ User-Cards-Orders-Order `fakeUsers`
  * [version 1.0.4](https://github.com/AlbertProfe/cifojava2022-2/tree/bfdbd6d638bf5c775f17632af17e9545de75cd59) : **branch cardsHashMap** to code a tentative of scheme User-Cards-Orders-Order `Menu`, `IOView`, `FrontController` and `UserController`
* version 1.1: Composition with Order class, refactor main scheme User-Cards-Orders-Order
* version 1.2: Login
* version 1.3: Inherence, card
* version 1.4: Inherence, user
* version 1.5: admin/user
* version 1.6: list users



