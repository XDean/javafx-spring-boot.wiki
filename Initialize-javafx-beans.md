- In javafx, we use `Initializable` to init controllers.
- In spring, we use `InitializingBean` to init beans.

In javafx-spring-boot world, we use `FxInitializable` to init javafx beans managed by spring (usually is controller).

```java
@FxThread
public interface FxInitializable {
  void initAfterFxSpringReady();
}
```

`initAfterFxSpringReady` will be executed in javafx UI thread after both spring and fxml beans injected.