2. CODE SNIPPET   
   1. Try

Try is a class that has a behavior similar with Option(from java.utils). Unlike the TRY { } CATCH { }, this class runs a 'run' method on a given function as a parameter. If the call fails with exception, the orThrow () method will rethrow the exception using a lambda function to *convert* the exception, otherwise the orThrow () method returns the result of the parameter function.


```java
// The classic try-catch way    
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

// The new try-catch way

public Integer addUser(User user) throws RemoteException {

	return run(repository::add, user)
		.orThrow(e -> new RemoteException(e.getMessage());
}
```


[View the implementation here](https://github.com/MihaiStanusoiu/ISS-Project/blob/master/org.confery.model/src/main/java/utils/Try.java)

