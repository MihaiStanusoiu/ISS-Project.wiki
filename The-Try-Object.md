### Overall Presentation

The try object is one of our main experiments with this project. At some point we looked over our code an we realised that most of it was between a `try` and `catch` block, due to the fact that we are moving a `System Exception` from our Repository to the front-end. In order to make our code shorter and to improve the overall readability we created the Try God Object. 

### Why Not

Well ... we created a lot of dependencies between this object and our core-code, but we consider this object to be a part of our internal framework. We control everything about this object and the price of dependency between this class and the rest of the project really paid off especially in the front-end.
 
NOTE: We don't recommend using something similar in a `real` product, this object it's just a helper for us to increases the speed of the app's development.




```java
// The NORMAL Way    
public Integer addUser(User user) throws RemoteException {
    try {
	return repository.add(user); // throws RepositoryException
    } catch (RepositoryException exception) {
        throw new RemoteException(exception.getMessage());
    }		
}
```


```java
import Try.*;

// The NEW Way
public Integer addUser(User user) throws RemoteException {
    return run(repository::add, user)
                .orThrow(exception -> new RemoteException(exception.getMessage());
}
```

[View the implementation here](https://github.com/MihaiStanusoiu/ISS-Project/blob/master/org.confery.model/src/main/java/utils/Try.java)

### Static But Powerful

We don't like `static` objects, but this one was an exception from our rule, due to his powerful capabilities. Just like `asList()`from `java.util` used by many developers, we use this object to run a function / method and handle it's exception in the same time.

### Basic Syntax

`runFunction(function, param1, param2 ...);`

| API                                        | Description                                                     |
|--------------------------------------------|-----------------------------------------------------------------|
| `orThrow(Function<X, Y> converter) throws Y` | Re-throws  an exception type `X` by converting it to type `Y`      |
| `orHandle(SimpleMethod<X> handler) `       | Handles an exception by applying a simple method                |
| `or(T other)`                              | Returns a default if the original function had thrown an exception |

### Usage

```java
Logger logger = Logger.getLogger(ControllerAddSubmissionView.class);
SimpleMethod<RemoteException> handler = exception -> 
                 logger.error(exception.getCause());
TagService tagService = runFunction(collectionService::tagService)
                 .orHandle(handler);
```
```java
runMethod(conferenceService::update, conference, update).orHandle(handler);
```
```java
Integer id = runFunction(submissionService::add, getCurrentSubmission())
                 .orHandle(handler);
```

```java
@Override
public void update(T element, T with) throws SystemException {
    // You don't have to convert the exception if you don't want to.
    runFunction(validator::validate, with).orThrow(exception -> exception);
    Session session = loader.getFactory().openSession();
    with.setId(element.getId());
    session.beginTransaction();
    session.update(with);
    session.getTransaction().commit();
    session.close();
}
```