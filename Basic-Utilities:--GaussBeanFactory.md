# GaussBeanFactory
GaussBeanFactory is a 'dynamic' factory for bean achievement

<blockquote>
    <p>
        GaussBeanFactory relies on underlying ApplicationContext. Please use
        it wisely if you are familiar with. In addition, you may use a new 
        context implemented by you own with setter method.
    </p>    
</blockquote>

## How to use it
### getBean
- no longer require context injection if you need an instance 'controlled' by container  
   ```java
   // suppose we have a service
    @Service
    public class serviceImpl {
    
        private BaseDao dao;
        
        // omit other methods
    }
   ```
   This is a normal Java bean that we usually create for our project and apparently it's controlled by ***Spring*** container(by default). Traditionally, we inject this service by `@Autowired` annotation if needed.
   ```java
   public class CarController
   
        private ServiceImpl service;
        
        @Autowired  // constructor injection
        public CarController(ServiceImpl service) {
            this.service = service;
        }
    }
   ```
   But now, this mechanism is no longer required by Gauss Engine. what you have to do is to call `GaussBeanFactory` with statid method --- `getBean`
   ```java
   ServiceImpl service = GaussBeanFactory.getBean(ServiceImpl.class);
   ```
   
   ### Create
   - What if we need an object that is not controlled by container. We have to use `new Object()` mechanism to create an object. Now `GaussBeanFactory` has done that for you
   ```java
   // suppose we have a Car object
   public class Car {
   
        private String name;
        
        private int year;
        
        private String driver;
        
        public Car() {}
        
        public Car(String name, int year, String driver) {
            this.name = name;
            this.year = year;
            this.driver = driver;
        }
        
        // omit getter and setter method
   }
   ```
   This is an ordinary plain Java object that we have to create it either use `new Car()` or Java reflection. Now `GaussBeanFactory` will do it for you
   ```java
   Car myCar = GaussBeanFactory.create(Car.class);
   ```
   However, we need to initialize an object, somehow, by constructor with some parameters. `Car myCar = new Car("my car", 1, "gauss");` for example. Now, `GaussBeanFactory` will find a proper constructor for you to create an object.
   ```java
   Car myCar = GaussBeanFactory.create(Car.class, "my car", 1, "gauss");
   ```
   - ***REMEMBER don't declare too many constructors and the number of args are same between two with same class type otherwise `GaussBeanFactory` will be confused***