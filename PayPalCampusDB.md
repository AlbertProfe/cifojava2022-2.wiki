# Version 2.0: PaypalCampusDB 

## Goal 

This major release will migrate the project to MAVEN and add a database: H2

## Description

PayPalCampus is an enterprise console application that manages the main operations on a University Campus performed by: teachers, students, and admin staff and save all data on DB.
 

## Preliminary works: **Planning Sprint**

[study how to connect java project to DB H2](https://github.com/AlbertProfe/cifojava2022-4/wiki)

There are 3 main ways to do it:

### (1) Java JDBC : demoMavenH2


Java™ database connectivity (JDBC) is the JavaSoft specification of a standard application programming interface (API) that allows Java programs to access database management systems. The JDBC API consists of a set of interfaces and classes written in the Java programming language.


Since [JDBC](https://www.ibm.com/docs/en/informix-servers/12.10?topic=started-what-is-jdbc) is a standard specification, one Java program that uses the JDBC API can connect to any database management system (DBMS), as long as a driver exists for that particular DBMS.

Project [repo](https://github.com/AlbertProfe/cifojava2022-4/tree/master/demoMavenH2) 


### (2) Entity Manager API: test-hibernate-jpa

Java Persistence API is a Java Specification and Standard for Object Relational Mapping (ORM). In Object Relational Mapping we create Java Objects which represents the database entities. ORM also provides an EntityManager which provides methods to create, delete, update and find the objects from database. 



Project [repo](https://github.com/AlbertProfe/cifojava2022-4/tree/master/test-hibernate-jpa)


### (3) JPA Data Spring Boot : libraryH2Command
Project [repo](https://github.com/AlbertProfe/cifojava2022-4/tree/master/libraryH2Command) 


## Versions and sprints

* Commit #2.0.0 **branch** to test `maven-H2-EntityManagerFactory`, that is we wil try the way (2) **Entity Manager API: test-hibernate-jpa**
  * [version 2.0.0](https://github.com/AlbertProfe/cifojava2022-2/tree/8fd0c15a187cca92da7c094cec4b1d0a20608bbf) : [migrate](https://www.jetbrains.com/help/idea/convert-a-regular-project-into-a-maven-project.html) to MAVEN
    * you can open an existing non-Maven project and add a Maven support via IntelliJ IDEA UI.
      * intellijidea [add](https://cifojava2022.slack.com/archives/C03FAGHSF32/p1652095490230429) framework suppord
    * now with `POM` file
  * [version 2.0.0](https://github.com/AlbertProfe/cifojava2022-2/tree/fc4bc574f4c2e0c0e189c6e292b0f345e95bd13a) : add classes and xml files to save data to DB H2, check [repo](https://github.com/AlbertProfe/cifojava2022-4/tree/master/test-hibernate-jpa)
    * create H2 db at local source
      * [url connection](https://cifojava2022.slack.com/archives/C03FAGHSF32/p1652095490230429)
      * [h2 console](https://cifojava2022.slack.com/archives/C03FAGHSF32/p1652095490230429)
    * define `persistence.xml` with a `unit-perisistence`
      * ber careful when create RESOURCES folder: define it [here](https://cifojava2022.slack.com/archives/C03FAGHSF32/p1652095490230429) **properly**
      * you MUST create a `META-INF` folder under `RESOURCES` maven-folder 
    * repository (DAO) class
    * `Entity Manager` and `Entity Manager Factory` `Utils`
* [version 2.0.0](https://github.com/AlbertProfe/cifojava2022-2/tree/6e7aa3432501ef9c63404226554b86432518a94e) : Merge pull request #9 from AlbertProfe/toMaven
* [version 2.1](https://github.com/AlbertProfe/cifojava2022-2/tree/d4ba0d4c933cc965735d2c4b9a346e1f0fdd9c95) : refactor model to DB H2 with: `card`
  * `@Entity`,
  * `@Table`,
  * `@Transient`, [Serializable Objects](https://docs.oracle.com/javase/tutorial/jndi/objects/serial.html#:~:text=To%20serialize%20an%20object%20means,interface%20or%20its%20subinterface%2C%20java.) : this field will not be saved to H2 because is not to be serialized, it indicates that a field is not to be persisted in the database.
  * `@GeneratedValue(strategy = GenerationType.AUTO)`,
  * `@ElementCollection`, to write an ArrayList java to a field register db as string.
  * `@CollectionTable`, to  write an ArrayList java to a **new table created by H2-hibernate-annotation** with the array-elements as a column

               @CollectionTable( 
                  name = "CARDS_BY_USER",
                  joinColumns = @JoinColumn(name = "USER_ID")
               )
     * [Java Persistence/ElementCollection](https://en.wikibooks.org/wiki/Java_Persistence/ElementCollection)
  * `@Column`,
  * [UML](https://drive.google.com/file/d/1EFK_AGyeZjDosGr_mHSlLW-JM_6R0mGU/view?usp=sharinghttps://drive.google.com/file/d/1EFK_AGyeZjDosGr_mHSlLW-JM_6R0mGU/view?usp=sharing) project `card`   ![UML v2.2](https://drive.google.com/uc?id=1EFK_AGyeZjDosGr_mHSlLW-JM_6R0mGU) 
* [version 2.2](https://github.com/AlbertProfe/cifojava2022-2/tree/0fb60e02cb1a844b03eb4ee7bb268c3ec7f363b0) : refactor model to DB H2 with: `user` and `order` and create `JPQL` Query in `UserRepository`
  * `manager.createQuery()` 

             List<User> resultsUserFound = 
                 manager.createQuery("SELECT user FROM User user WHERE user.email LIKE :email")
                .setParameter("email", userEmail).getResultList();
  * Folder tree project `maven`![Folder Tree v2.2](https://drive.google.com/uc?id=1KVsnoGU7unxUUKHSd-c6B0O59HwAmtlj) 
* [version 2.3](https://github.com/AlbertProfe/cifojava2022-2/tree/ccbb7a9f1710672b5decdcef6605f7850e011d4f) : refactor to test `getUserByEnmail()`, `getAllUsers()`, `UserRepository`, `UserService` with query and `CardRepository`, `OrderRepository` and `test`
  * DB H2 scheme, `User`, `Card` and `Order`![DB H2 sheme](https://drive.google.com/uc?id=1sPaREPn6vKcrZwfY0VryD64WZLV-TKJJ) 
* [version 2.4](https://github.com/AlbertProfe/cifojava2022-2/tree/7e7f20c6cee98a36737a25e61358d67935f453f1) : after `repository domain`, need to [refactor](https://drive.google.com/drive/folders/1EFYEzTDTtTXHYkTGdaDI4qYRHOFk48R3?usp=sharing) `controller domain`. To start with `createUser()` in `UserController` from `List<>` to `UerRepository` linked to H2 BD
   * [version 2.4.1](https://github.com/AlbertProfe/cifojava2022-2/tree/90dede7bc5fad93119b8af404e73db15bb52247b) : refactor [getCardsByUser()](https://drive.google.com/drive/folders/1dmnroH-FRmSGStlBgFKxem6ndNKRDixI?usp=sharing), [getUserEmails()](https://drive.google.com/drive/folders/1xbAN3DV6vilUqFlDJPjpk1kkdyalqusO?usp=sharing), [printMembers()](https://drive.google.com/drive/folders/11A9sgQi_VqR6XW9HGR6af5CJrdXYRT-D?usp=sharing), `controller domain`: `UserController` from `List<>` to `UerRepository` linked to H2 BD. 
   * [version 2.4.2](https://github.com/AlbertProfe/cifojava2022-2/tree/d7e07608e159234506a83243a6875e5644f327dd) : refactor [createCard()](https://drive.google.com/drive/folders/13KrQ9zz4yq2er6YukcnUIIG9PgwyRyFy?usp=sharing), `controller domain`: `cardController` from `List<>` to `cardRepository` linked to H2 BD
   * [version 2.4.3](https://github.com/AlbertProfe/cifojava2022-2/tree/0615517cfbb66b570f2e377d0ae8622188a3ddfd) : refactor  `changePin()`, `controller domain`: `cardController` from `List<>` to `cardRepository` linked to H2 BD, `IOView` to show cards
   * [version 2.4.4](https://github.com/AlbertProfe/cifojava2022-2/tree/9499607d2e4fbb8a46f4b2d1ec05587fb88a13cb) : refactor `transfer()`, `controller domain`: `cardController` from `List<>` to `cardRepository` linked to H2 BD, `IOView` to show cards and user email destination
   * [version 2.4.5](https://github.com/AlbertProfe/cifojava2022-2/tree/c9e94cb3ea7cdb9aea8c1e2087ccd86fcc02603f) : refactor `deposit()`, `controller domain`: `cardController` from `List<>` to `cardRepository` linked to H2 BD,  `IOView` to show cards to deposit amount
   * [version 2.4.6](https://github.com/AlbertProfe/cifojava2022-2/tree/a53dc9389e2c08db8aa5033d1e2b7738c0c3ea7c) : refactor  `buy()`, `controller domain`: `cardController` from `List<>` to `cardRepository` linked to H2 BD, `IOView`



