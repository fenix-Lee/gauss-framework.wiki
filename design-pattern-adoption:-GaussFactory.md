# GaussFactory  
`GaussFactory` is a base-class for all 'factory' class if we need to 'create' required entities.  
## composition 
Frequently, we use design pattern in our project for low decoupled mechanism but most of time we are not aware of the advantage of design patterns and even we are ignore implementing it.  

Now, Gauss Engine provide a new way to 'decouple' your project.  

Consider we have many modules(components/steps) that we need to combine some of them based on runtime-situation for business. For example: 
```java
public interface Operation extends Module<Operation.FlowChart> {

    public static class FlowChart extends ModuleProposal {

    }
}
```
- suppose we have an operation interface, a base type for all components. 
then we create some components implemented by `Operation`
```java
// implementation 1
public class component1 implements Operation {

    @Override
        public void handle(Operation.FlowChart proposal) {
            // implement code here
            System.out.println("--- component 1 ---");
        }
}
// implementation 2
public class component2 implements Operation {

    @Override
        public void handle(Operation.FlowChart proposal) {
            // implement code here
            System.out.println("--- component 2 ---");
        }
}
// implementation 3
public class component3 implements Operation {

    @Override
        public void handle(Operation.FlowChart proposal) {
            // implement code here
            System.out.println("--- component 3 ---");
        }
}
```
### `@Chain`
`@Chain` annotation is a meta data for all modules. 
```java
// implementation 1
@Chain(factory = DefaultFactory.class, sequence = 1)
public class component1 implements Operation {

    @Override
        public void handle(Operation.FlowChart proposal) {
            // implement code here
            System.out.println("--- component 1 ---");
        }
}
// implementation 2
@Chain(factory = DefaultFactory.class, sequence = 2)
public class component2 implements Operation {

    @Override
        public void handle(Operation.FlowChart proposal) {
            // implement code here
            System.out.println("--- component 2 ---");
        }
}
// implementation 3
@Chain(factory = DefaultFactory.class, sequence = 3)
public class component3 implements Operation {

    @Override
        public void handle(Operation.FlowChart proposal) {
            // implement code here
            System.out.println("--- component 3 ---");
        }
}
```
- you may confuse the parameter `factory`, we will explain later
- the second parameter `sequence` indicates the position of the component

### Factory
Now we need to define our 'factory' class to 'produce' all of this component. 
```java
@Creator
public class DefaultFactory extends GaussFactory<Operation, FactoryService> {


}

```
- This is why we need `factory` parameter in `@Chain` annotation. We need to know by which factory class the component needs to be recognized.
- Don't forget `@Creator` annotation for factory class

Last but not least. 
```java
@Creator
public class DefaultFactory extends GaussFactory<Operation, FacotryService> {
    public static final Function<List<Operation>, Service> SERVICE_FUNCTION = t -> {
      FactoryService service = new FactoryService();
      service.setModules(t);
      return service;
    };
}
```
All set. Now it's time to call factory
```java
DefaultFactory factory = GaussFactoryGenerator.INSTANCE.getFactory(DefaultFactory.class);
FactoryService service = fintechFactory.manufacture(DefaultFactory.SERVICE_FUNCTION);
```
- If we want to reuse some of components, just use `@Chains` and multipule `@Chian` annotations within