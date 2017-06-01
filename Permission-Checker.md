used in [GenericManager](https://github.com/MihaiStanusoiu/ISS-Project/blob/develop/org.confery.network/src/main/java/manager/GenericManager.java)

**Permission checker** is a complex way to determine which operation is permitted for each user entity. The operation is represented by a BiFunction (a functional interface which has a two parameter function, the _User Entity_ and the _database user_,that returns the type _Bool_ and throws the exception _E_. You can see its implementation [here](https://github.com/MihaiStanusoiu/ISS-Project/blob/master/org.confery.model/src/main/java/function/ThrowBiFunction.java) ).
```
PermissionChecker<T>     
  Dictionary<OperationType: BiFunction<UserEntity,T,R,E>>
```
The concept solves the problem of identifying which role every user has, and the actions that are permitted for that certain role. Since its implementation is based on the **builder pattern** the checker is easy to use and easy to read.  Using a dictionary that maps the relationship between the users and their operations, the role is easily identified.

Example:
```java
checker.isAllowed(active).toDelete().theObject(element);
```
Where: **checker** is the protected concept described above, **active** is the current UserEntity, **toDelete()** is the operation in question and **element** is the object to be deleted
```java
public PermissionChecker<T> isAllowed(UserEntity user) {
        this.active = user;
        return this;
    }
```
The **isAllowed()** method is a clear example of the builder pattern, returning the entity itself after it has set his own attribute (active) to user.

You can see its implementation [here](https://github.com/MihaiStanusoiu/ISS-Project/blob/develop/org.confery.model/src/main/java/checker/PermissionChecker.java)


![Checker_package](https://www.dropbox.com/s/0h2rqns86jv238d/checker.png?dl=0)
