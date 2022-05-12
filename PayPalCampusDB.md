# Version 2.0: PaypalCampusDB 

## Goal 

This major release will migrate the project to MAVEN and add a database: H2

## Description

PayPalCampus is an enterprise console application that manages the main operations on a University Campus performed by: teachers, students, and admin staff and save all data on DB.
 

## Preliminary works: **Planning Sprint**

[study how to connect java project to DB H2](https://github.com/AlbertProfe/cifojava2022-4)


## Versions and sprints

* Commit #2.0.0 **branch** to test maven-H2-EntityManagerFactory
  * [version 2.0.0](https://github.com/AlbertProfe/cifojava2022-2/tree/8fd0c15a187cca92da7c094cec4b1d0a20608bbf) : migrate to MAVEN
  * [version 2.0.0](https://github.com/AlbertProfe/cifojava2022-2/tree/fc4bc574f4c2e0c0e189c6e292b0f345e95bd13a) : add classes to save data to DB H2
* [version 2.0.0](https://github.com/AlbertProfe/cifojava2022-2/tree/6e7aa3432501ef9c63404226554b86432518a94e) : Merge pull request #9 from AlbertProfe/toMaven
* [version 2.1](https://github.com/AlbertProfe/cifojava2022-2/tree/d4ba0d4c933cc965735d2c4b9a346e1f0fdd9c95) : refactor model to DB H2 with: card
  * `@Entity`,
  * `@Table`,
  * `@Transient`, [Serializable Objects](https://docs.oracle.com/javase/tutorial/jndi/objects/serial.html#:~:text=To%20serialize%20an%20object%20means,interface%20or%20its%20subinterface%2C%20java.) : this field will not be saved to H2 because is not to be serialized, it indicates that a field is not to be persisted in the database.
  * `@GeneratedValue(strategy = GenerationType.AUTO)`,
  * `@ElementCollection`,
  * `@CollectionTable( name="CARDS_BY_USER",`
            `joinColumns=@JoinColumn(name="USER_ID")`
    `))`, [Java Persistence/ElementCollection](https://en.wikibooks.org/wiki/Java_Persistence/ElementCollection)
  * `@Column`,
* [version 2.2](https://github.com/AlbertProfe/cifojava2022-2/tree/0fb60e02cb1a844b03eb4ee7bb268c3ec7f363b0) : refactor model to DB H2 with: user
* [version 2.3]() : refactor model to DB H2 with: order