# Version 1.0: PaypalCampus (login/user/admin/credit/debit/order)

## Goal 

This major release will grow the project `MyWorld` in complexity and volume. 
It will have more classes, thus the Model will grow. And more relationships, the composition will be more elaborated and inherence will be presented.


## Description

PayPalCampus is an enterprise console application that manages the main operations on a University Campus performed by: teachers, students, and admin staff. All campus' members will have a PayPal-style card and they will operate with it around the campus: restaurants, book shops, etc.

 

## Preliminary works: **Planning Sprint**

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
* new classes, objects and refactoring: 
    * `order` and `login`
    * new controllers & service: `CardController` and `CardService` 
    * new menus
    * new IO
    * inherence families : user and card


## Versions and sprints

* version 1.0: credit and debit card
  * [version 1.0.1](https://github.com/AlbertProfe/cifojava2022-2/tree/f01d43eda4f39d6777f15a7dfb45f8316a58ffa8): debit and credit card and CardTest `debit` and `credit`

  * [version 1.0.2](https://github.com/AlbertProfe/cifojava2022-2/tree/cardsHashMap) : **branch cardsHashMap** to code a _scheme-tentative_ User-Cards-Orders-Order `createUser`  
  * [version 1.0.3](https://github.com/AlbertProfe/cifojava2022-2/tree/bfdbd6d638bf5c775f17632af17e9545de75cd59) : **branch cardsHashMap** to code a _scheme-tentative_ User-Cards-Orders-Order `fakeUsers`
  * [version 1.0.4](https://github.com/AlbertProfe/cifojava2022-2/tree/db7019949ec69b8d4527f55812b943d55734e011) : **branch cardsHashMap** to code a _scheme-tentative_ User-Cards-Orders-Order `Menu`, `IOView`, `FrontController` and `UserController`
    * [version 1.0.4.1](https://github.com/AlbertProfe/cifojava2022-2/tree/e8c0499dd6b552842359e091938a170ec75a8850) : **branch cardsHashMap** to code a _scheme-tentative_ User-Cards-Orders-Order `IOView`, `FrontController` and `UserController` to work with utilities, random, listMembers and `createPassword`, `createEmail`, `createCardType`, `createCardPin` and `createCardNumber`
    * [version 1.0.4.2](https://github.com/AlbertProfe/cifojava2022-2/tree/ff57700d8b1ec7628bece451ae98f9bcbd1e8c3f) : **branch cardsHashMap** to code a _scheme-tentative_ User-Cards-Orders-Order, `showCardsByUser()` and `getCardsByUser()` previous to `buy()`
    * [version 1.0.4.3](https://github.com/AlbertProfe/cifojava2022-2/tree/aff3caea7a5790d86197d808798b5cc8ed472cd6) : **branch cardsHashMap** to code a _scheme-tentative_ User-Cards-Orders-Order, `showAndPickLoop()` previous to `buy()`, so `showAndPickLoop()` => `showCardsByUser()` => `getCardsByUser()` and `buyRequest` `HashMap<String, String>` to finish `buy()` in `view/IOView`,  `buy()`  _tentative_ in `controller/CardController`
    * [version 1.0.4.4](https://github.com/AlbertProfe/cifojava2022-2/tree/6701a9893e292860ee65d238af6c4e2af952a781) : **branch cardsHashMap** to code a _scheme-tentative_ User-Cards-Orders-Order,  `buy()` _refactor_ in `controller/CardController`
      * output: [execution console](https://docs.google.com/document/d/1AE2-FSaucLuqS5TBX83r72U-ryFW3VlYk1XxLDo58MQ/edit?usp=sharing)
    * [version 1.0.4.5](https://github.com/AlbertProfe/cifojava2022-2/tree/8ca3bf8b9186f24c919b90913a7b32e60f68bdab) : **branch cardsHashMap** to code a _scheme-tentative_ User-Cards-Orders-Order, refactor `trransfer()`, `changePin()` and `deposit()`
    * [version 1.0.4.6](https://github.com/AlbertProfe/cifojava2022-2/tree/9a3f39257015caa7c60ae7ed21a4e1889ca8869c) : **branch cardsHashMap** to code a _scheme-tentative_ User-Cards-Orders-Order, refactor `buy()` in `IOView`, `createCard()`
    * [version 1.0.4.7](https://github.com/AlbertProfe/cifojava2022-2/tree/374f8c8f30f301760bc0618c02195969d5210e38) : **branch cardsHashMap** to code a _scheme-tentative_ User-Cards-Orders-Order, refactor `buy()` in `IOView`  
* [version 1.1](https://github.com/AlbertProfe/cifojava2022-2/tree/d46cecaf8f878dc2774df2447dfc4d92684a7189): Composition with Order class, refactor main scheme User-Cards-Orders-Order, [pull-request](https://github.com/AlbertProfe/cifojava2022-2/tree/d46cecaf8f878dc2774df2447dfc4d92684a7189) from **branch cardsHashMap**

* [version 1.2](https://github.com/AlbertProfe/cifojava2022-2/tree/81874794f8a014202b644868475345e92ef9de26): `Login` feature
  * [version 1.2.1](https://github.com/AlbertProfe/cifojava2022-2/tree/2e80a607bfbb89b5f3ba2518edfb33416f225d9b): `printData` feature
  *  [output](https://docs.google.com/document/d/1DcCladM82SlAjYX0wG6wobVZOR-jExDlD_oGo571Jpw/edit?usp=sharing)
* version 1.3: ~~Inherence, card~~ to version 2.x

* version 1.4: ~~Inherence, user~~ to version 2.x
* version 1.5: ~~admin/user~~ to version 2.x
* version 1.6: ~~list users~~ to version 2.x



