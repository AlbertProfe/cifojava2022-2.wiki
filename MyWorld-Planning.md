# Version 0.0: Create Project and basic classes

## Description

We are craeting a **Java SE project** with three classes and five operations to _manage a Credit Card._

Classes:
* [Main](https://github.com/AlbertProfe/cifojava2022-2/blob/master/MyWorld/src/com/company/Main.java)
  * just one `Scanner reader`
  * while loop with all options
  * options and features (operations) defined by if-else-if
  * every operation un `public static void` within Main class
  * `ArrayList` where we save all users
* [User](https://github.com/AlbertProfe/cifojava2022-2/blob/master/MyWorld/src/com/company/User.java) ( just an `@Entit`y class)
* [Card](https://github.com/AlbertProfe/cifojava2022-2/blob/master/MyWorld/src/com/company/Card.java) ( just an `@Entity` class)

**Features** to user (operations in `public static` methods in Main):
* 1-createUser
* 2-changePin
* 3-transfer
* 4-deposit

## Topics

### Ask-io or methods-io

We tried and tested both branches and eventually we are going to use `io-ask` so far
* [io-ask](https://github.com/AlbertProfe/cifojava2022-2/tree/io-ask)
* [io-methods](https://github.com/AlbertProfe/cifojava2022-2/tree/io-methods)

### Methods implemention

**Main Controller**

*  `public static void createUser(Scanner reader, ArrayList users)` ; [createUser](https://github.com/AlbertProfe/cifojava2022-2/blob/02258160d1c9db1556dc2033b7fcca1c5dbe0a17/MyWorld/src/com/company/Main.java#L49)
* `public static void changePin(Scanner reader, ArrayList<User> users)` : [changePin](https://github.com/AlbertProfe/cifojava2022-2/blob/7dc7ad289a2fff6f3395b539e51a401676604079/MyWorld/src/com/company/Main.java#L68)
*  `public static void transfer(Scanner reader, ArrayList users)` ; [transfer](https://github.com/AlbertProfe/cifojava2022-2/blob/c6c2c5a53e44f58d42ac4a182465401a89aa7dc6/MyWorld/src/com/company/Main.java#L84)
*  `public static void deposit(Scanner reader, ArrayList users)` ; [deposit](https://github.com/AlbertProfe/cifojava2022-2/blob/02258160d1c9db1556dc2033b7fcca1c5dbe0a17/MyWorld/src/com/company/Main.java#L105)



**Main Service**

*  `public static int isCardNumberError(int cardNumber, ArrayList<User> users)` ; [isCardNumberError](https://github.com/AlbertProfe/cifojava2022-2/blob/02258160d1c9db1556dc2033b7fcca1c5dbe0a17/MyWorld/src/com/company/Main.java#L145)
*  `public static int isCardNumber(int cardNumber, ArrayList<User> users)` ; [isCard](https://github.com/AlbertProfe/cifojava2022-2/blob/7dc7ad289a2fff6f3395b539e51a401676604079/MyWorld/src/com/company/Main.java#L107)
*  `public static void updatePin (Scanner reader, ArrayList<User> users , int position)` ; [updatePin](https://github.com/AlbertProfe/cifojava2022-2/blob/32578667029a346cfb47dc0a66d7850b573468f1/MyWorld/src/com/company/Main.java#L120)
*  `public static boolean isAmount(Scanner reader, ArrayList<User> users, int position, Double aomunt)` ; [isAmount](https://github.com/AlbertProfe/cifojava2022-2/blob/c6c2c5a53e44f58d42ac4a182465401a89aa7dc6/MyWorld/src/com/company/Main.java#L144)
*  `public static void makeTransfer(int originPosition, int destinationPosition, Double amount, ArrayList<User> users)` ; [makeTransfer](https://github.com/AlbertProfe/cifojava2022-2/blob/c6c2c5a53e44f58d42ac4a182465401a89aa7dc6/MyWorld/src/com/company/Main.java#L150)
*  `private static void makeDeposit(int position, Double amount, ArrayList<User> users)` ; [makeDeposit](https://github.com/AlbertProfe/cifojava2022-2/blob/02258160d1c9db1556dc2033b7fcca1c5dbe0a17/MyWorld/src/com/company/Main.java#L186)



**Main Utils**

*  `public static String ask(Scanner reader, String string)` ; [ask](https://github.com/AlbertProfe/cifojava2022-2/blob/02258160d1c9db1556dc2033b7fcca1c5dbe0a17/MyWorld/src/com/company/Main.java#L123)
 

**Card**

*  `public void removeAmount(Double aomunt)` ; [removeAmount](https://github.com/AlbertProfe/cifojava2022-2/blob/c6c2c5a53e44f58d42ac4a182465401a89aa7dc6/MyWorld/src/com/company/Card.java#L62)
*  `ublic void addAmount(Double aomunt)` ; [addAmount](https://github.com/AlbertProfe/cifojava2022-2/blob/c6c2c5a53e44f58d42ac4a182465401a89aa7dc6/MyWorld/src/com/company/Card.java#L66)



## Output: images amd links

Ouput execution (1) JAVA SE IntellJidea, JAVA 16
![Ouput execution (1) JAVA SE IntellJidea, JAVA1 6](https://drive.google.com/uc?export=view&id=15aIcZ5bHlYdLqHC-adOWElp9oxQa-ax7)

Ouput execution (2) JAVA SE IntellJidea, JAVA 16
![Ouput execution (2) JAVA SE IntellJidea, JAVA1 6](https://drive.google.com/uc?export=view&id=1qXjMG02qieyDjWPyx438yRf5kvYqwGK7)


