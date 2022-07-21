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
   - suppose we have a service
   ```java
    @Service
    public class serviceImpl {
    
        private BaseDao name;

        public Car(){}
        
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