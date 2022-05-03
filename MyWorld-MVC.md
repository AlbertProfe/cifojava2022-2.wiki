# Version 0.1: MyWorld Basic Project MVC and Domains

## Goal
From a very basic three-classes project we transform this release (through intense refactoring) into an MVC pattern with packages, domains, and tests.

## Description
MyWorld is a console application that manages the main five operations of user-card composition classes: create a user, make a transfer within cards, make a deposit, change the card pin and make a loan.
## Description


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