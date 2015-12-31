# Using [CDI](http://cdi-spec.org/) in a Java SE application

[Weld](http://weld.cdi-spec.org/) allows us to use CDI in Java SE applications. All we need to do (according to the documentation) is to include the weld-se jar as a dependency in our project:

```xml
<dependency>
    <groupId>org.jboss.weld.se</groupId>
    <artifactId>weld-se</artifactId>
    <version>${weld.version}</version>
</dependency>
```

But unfortunately with that I could not create a self executable jar. So I used the following dependencies:

```xml
<dependency>
    <groupId>org.jboss.weld.se</groupId>
    <artifactId>weld-se-core</artifactId>
    <version>${weld.version}</version>
</dependency>
<dependency>
    <groupId>org.jboss.weld</groupId>
    <artifactId>weld-core-impl</artifactId>
    <version>${weld.version}</version>
</dependency>
```

and I configured the maven build process to copy the dependencies in a lib folder.

[For more information see Weld documentation - Java SE](http://docs.jboss.org/weld/reference/latest-master/en-US/html/environments.html#weld-se)

# JavaFX & CDI - FXMLLoaderProducer

To enable injection in FXML controllers, we need to configure JavaFX so that controller objects are created by CDI. To do that we have to provide a Producer class whose responsibility will be to create FXMLLoader instances that are able to load FXML GUIs and instantiate controllers using CDI.
[see FXMLLoaderProducer class](https://github.com/thomastrinn/AddressBookJavaFX8/blob/master/src/main/java/com/thomas/addressbook/FXMLLoaderProducer.java)

# Creating the Address Book GUI

The GUI of the application is based on the [JavaFX: Mastering FXML - 3 Creating an Address Book with FXML](https://docs.oracle.com/javase/8/javafx/fxml-tutorial/fxml_tutorial_intermediate.htm) tutorial.

# Using JPA with CDI in a Java SE application

To enable injection of the EntityManager I created a Producer class. The Producer class produces one EntityManager for each thread ([EntityManagerProducer](https://github.com/thomastrinn/AddressBookJavaFX8/blob/master/src/main/java/com/thomas/addressbook/transaction/EntityManagerProducer.java)).

To hide transaction management I created the [@Transactional](https://github.com/thomastrinn/AddressBookJavaFX8/blob/master/src/main/java/com/thomas/addressbook/transaction/Transactional.java) annotation. By using that annotation it will create a new transaction if there isn't an active one, otherwise it will continue the execution in the active one.