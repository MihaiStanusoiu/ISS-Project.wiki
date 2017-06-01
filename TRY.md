2. CODE SNIPPET   
   1. Try

Try este o clasa care are un comportament similar cu Optional(din java.utils). Spre deosebire de versiunea TRY{} CATCH{} ,
aceasta clasa ruleaza o metoda 'run' pe o functie data ca parametru. Daca apelul esueaza cu exceptie, metoda orThrow() va rearunca exceptia folosind o functie lambda de *conversie* a exceptiei , altfel metoda orThrow() returneaza rezultatul functiei parametru.


```java
// Metoda clasica try-catch    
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

// Metoda noua try

public Integer addUser(User user) throws RemoteException {

	return run(repository::add, user)
		.orThrow(e -> new RemoteException(e.getMessage());
}
```
```java
public class Try<T, E extends Throwable> {

    private T element;
    private E exception;

    public Try(T element) {
        this.element = element;
        this.exception ``= null;
    }

    public Try(E exception) {
        this.element = null;
        this.exception = exception;
    }

    public T getElement() {
        return element;
    }

    public E getException() {
        return exception;
    }

    public Boolean hasException() {
        return exception != null;
    }

    public Boolean hasElement() {
        return element != null;
    }

    public T or(T other) {
        return element != null ? element : other;
    }

    @SuppressWarnings("unchecked")
    public <X> X get() {
        return element != null ? (X) element: (X) exception;
    }

    public <X extends Exception> T orThrow(Function<E, X> converter) throws X {
        if (element != null) {
            return element;
        }
        throw converter.apply(exception);
    }

    @SuppressWarnings("all")
    public T orHandle(SimpleMethod<E> handler) {
        if (element != null) {
            return element;
        }
        handler.accept(exception);
        return null;
    }

    @SuppressWarnings("unchecked")
    public static <E extends Throwable> Try<Boolean, E>
    runFunction(ThrowEmptyMethod<E> method) {
        try {
            method.accept();
            return new Try(true);
        } catch (Throwable exception) {
            return new Try(exception);
        }
    }
    @SuppressWarnings("unchecked")
    public static <T, E extends Throwable> Try<Boolean, E>
    runFunction(ThrowMethod<T, E> method, T param) {
        try {
            method.accept(param);
            return new Try(true);
        } catch (Throwable exception) {
            return new Try(exception);
        }
    }

    @SuppressWarnings("unchecked")
    public static <T1, T2, E extends Throwable> Try<Boolean, E>
    runFunction(ThrowBiMethod<T1, T2, E> method, T1 param1, T2 param2) {
        try {
            method.accept(param1, param2);
            return new Try(true);
        } catch (Throwable exception) {
            return new Try(exception);
        }
    }

    @SuppressWarnings("unchecked")
    public static <T1, T2, T3, E extends Throwable> Try<Boolean, E>
    runFunction(ThrowTripleMethod<T1, T2, T3, E> method, T1 param1, T2 param2, T3 param3) {
        try {
            method.accept(param1, param2, param3);
            return new Try(true);
        } catch (Throwable exception) {
            return new Try(exception);
        }
    }

    @SuppressWarnings("unchecked")
    public static <T1, T2, T3, T4, E extends Throwable> Try<Boolean, E>
    runFunction(ThrowQuintupleMethod<T1, T2, T3, T4, E> method, T1 param1, T2 param2, T3 param3, T4 param4) {
        try {
            method.accept(param1, param2, param3, param4);
            return new Try(true);
        } catch (Throwable exception) {
            return new Try(exception);
        }
    }

    @SuppressWarnings("unchecked")
    public static <T1, T2, T3, T4, T5, E extends Throwable> Try<Boolean, E>
    runFunction(ThrowQuadrupleMethod<T1, T2, T3, T4, T5, E> method, T1 param1, T2 param2, T3 param3, T4 param4, T5 param5) {
        try {
            method.accept(param1, param2, param3, param4, param5);
            return new Try(true);
        } catch (Throwable exception) {
            return new Try(exception);
        }
    }

    @SuppressWarnings("unchecked")
    public static <T1, T2, T3, T4, T5, T6, E extends Throwable> Try<Boolean, E>
    runFunction(ThrowSextupletMethod<T1, T2, T3, T4, T5, T6, E> method, T1 param1, T2 param2, T3 param3, T4 param4, T5 param5, T6 param6) {
        try {
            method.accept(param1, param2, param3, param4, param5, param6);
            return new Try(true);
        } catch (Throwable exception) {
            return new Try(exception);
        }
    }

    @SuppressWarnings("unchecked")
    public static <T, R, E extends Throwable> Try<R, E>
    runFunction(ThrowFunction<T, R, E> function, T param) {
        try {
            return new Try(function.apply(param));
        } catch (Throwable exception) {
            return new Try(exception);
        }
    }

    @SuppressWarnings("unchecked")
    public static <R, E extends Throwable> Try<R, E>
    runFunction(ThrowEmptyFunction<R, E> function) {
        try {
            return new Try(function.apply());
    } catch (Throwable exception) {
            return new Try(exception);
        }
    }

    @SuppressWarnings("unchecked")
    public static <T1, T2, R, E extends Throwable> Try<R, E>
    runFunction(ThrowBiFunction<T1, T2, R, E> function, T1 param1, T2 param2) {
        try {
            return new Try(function.apply(param1, param2));
        } catch (Throwable exception) {
            return new Try(exception);
        }
    }

    @SuppressWarnings("unchecked")
    public static <T1, T2, T3, R, E extends Throwable> Try<R, E>
    runFunction(ThrowTripleFunction<T1, T2, T3, R, E> function, T1 param1, T2 param2, T3 param3) {
        try {
            return new Try(function.apply(param1, param2, param3));
        } catch (Throwable exception) {
            return new Try(exception);
        }
    }

    @SuppressWarnings("unchecked")
    public static <T1, T2, T3, T4, R, E extends Throwable> Try<R, E>
    runFunction(ThrowQuintupleFunction<T1, T2, T3, T4, R, E> function, T1 param1, T2 param2, T3 param3, T4 param4) {
        try {
            return new Try(function.apply(param1, param2, param3, param4));
        } catch (Throwable exception) {
            return new Try(exception);
        }
    }

    @SuppressWarnings("unchecked")
    public static <T1, T2, T3, T4, T5, R, E extends Throwable> Try<R, E>
    runFunction(ThrowQuadrupleFunction<T1, T2, T3, T4, T5, R, E> function, T1 param1, T2 param2, T3 param3, T4 param4, T5 param5) {
        try {
            return new Try(function.apply(param1, param2, param3, param4, param5));
        } catch (Throwable exception) {
            return new Try(exception);
        }
    }

    @SuppressWarnings("unchecked")
    public static <T1, T2, T3, T4, T5, T6, R, E extends Throwable> Try<R, E>
    runFunction(throwSextupletFunction<T1, T2, T3, T4, T5, T6, R, E> function, T1 param1, T2 param2, T3 param3, T4 param4, T5 param5, T6 param6) {
        try {
            return new Try(function.apply(param1, param2, param3, param4, param5, param6));
        } catch (Throwable exception) {
            return new Try(exception);
        }
    }

}
```


