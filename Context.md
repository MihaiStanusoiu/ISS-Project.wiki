used in **Front-End**

The **Context** concept is a faster way to manipulate a set of views and fxml in order to organize the elements that a client can see at some point. At it's core it uses the reflections framework to identify the @Context<Type> among annotations inside the client.

```java
@FXML @Context<UserType>
private Button button;
private ContextCore context;
public Controller(){
    context.in(this).forType(UserType).doSomething();
}
```
The concept helps avoid repeated code by changing the visibility of the fxml elements in the same controller, depending on the UserType given at a certain point. 

You can see its implementation [here](https://github.com/MihaiStanusoiu/ISS-Project/blob/develop/org.confery.client/src/main/java/context/CoreContext.java)