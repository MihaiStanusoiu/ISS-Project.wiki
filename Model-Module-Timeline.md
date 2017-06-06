
### Introduction

This diagram represents the timeline of the **model** module including all stages of its realisation.

![](http://i.imgur.com/d6c8SyW.png)


### First Problem
The first problem we encountered in the module was the transformation from the relational perspective of our database entities to an object-oriented perspective for our application internal data.

We tried to design an **"Interactor"** object between our Repository and Domain in order to convert the 
Hibernate's entities into normal objects that are able to be travel between the client device and the server.
 
This first idea created some problems in the application's structure: the _"position"_ in the application's architecture for such an object was incorrect or at least **inconvenient** (due to the limited time we had in order to create the finished product), so we moved the whole concept from the space between our **Repository** and **Domain**, to the end of the module, between the **Service** and the **Model**.

### Hibernate 

The next problem was represented by our lack of experience with Hibernate, the whole **domain** package had serious problems. Some of them were fixed later on, for example we limited the ability to update the entity's relationship fields by setting the **updatable** flag to false -- because when we update an entity we don't want to delete (set to null) it's relationships.

```*.java
// This is a relationship column
@ManyToOne(targetEntity = ConferenceEntity.class)
@JoinColumn(name = "ID_CONFERENCE", updatable = false)
private ConferenceEntity conference;
```

Some of the problems remained unsolved to this day due to the limited amount of time, for example we use `FetchType.EAGER` in order to get the data out of the database instead of `FetchType.LAZY`. This task remained in our internal TODO list.

### Working with Design Patterns

Our main focus while working on the **model** module was to keep the objects as extendable as possible, that's why we chose to apply different design patterns based on our needs, with proved to be a difficult task, due to our lack of experience. We applied design patterns like **Strategy Pattern** and **Builder Pattern** in **order to support composition over inheritance.**


