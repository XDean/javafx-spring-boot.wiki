# Hello JavaFX-Spring-Boot!

[![source code](https://img.shields.io/badge/view-source%20code-green.svg)](../tree/master/src/test/java/xdean/jfx/spring/sample)

1. Create FXML and Controller like normal JavaFX application.

[*Sample.fxml*](../tree/master/src/test/resources/Sample.fxml)

```xml
<HBox xmlns:fx="http://javafx.com/fxml" fx:controller="xdean.jfx.spring.sample.SampleController">
  <Button fx:id="button" text="sayHello" onAction="#sayHello"/> 
</HBox>
```

[*SampleController.java*](../tree/master/src/test/java/xdean/jfx/spring/sample/SampleController.java)

```java
public class SampleController {
  @FXML
  Button button;
  
  @FXML
  public void sayHello() {
  }
}
```

2. How to say hello? Provide a service!

[*SampleService.java*](../tree/master/src/test/java/xdean/jfx/spring/sample/SampleService.java)

```java
public interface SampleService {
  void sayHello();
}
```

[*SampleServiceImpl.java*](../tree/master/src/test/java/xdean/jfx/spring/sample/SampleServiceImpl.java)

```java
@Service
public class SampleServiceImpl implements SampleService {
  @Override
  public void sayHello() {
    System.out.println("Hello javafx-spring-boot!");
  }
}
```

3. Inject the service into the controller

```java
public class SampleController {
  @FXML
  Button button;
  
  @Inject
  SampleService service;
  
  @FXML
  public void sayHello() {
    service.sayHello();
  }
}
```

4. Let spring context manage the controller

```java
@FxController(fxml = "/Sample.fxml")
public class SampleController {
  ...
}
```

5. Create an entrance to start the application and show the fxml.

[*SampleApp.java*](../tree/master/src/test/java/xdean/jfx/spring/sample/SampleApp.java)

```java
@SpringFxApplication // indicate this is a spring-fx application
public class SampleApp implements FxApplication { // FxApplication play the entrance role like javafx's Application
  public static void main(String[] args) {
    SpringApplication.run(SampleApp.class, args); // run as spring application
  }

  @Inject
  FxmlResult<SampleController, Parent> fxml; // load and inject the controller

  @Override
  public void start(Stage stage) throws Exception {
    Scene scene = new Scene(fxml.getRoot(), 400, 300);
    stage.setTitle("Hello JavaFX-Spring-Boot");
    stage.setScene(scene);
    stage.show();
  }
}
```

Now you can run the fx application as spring boot application!