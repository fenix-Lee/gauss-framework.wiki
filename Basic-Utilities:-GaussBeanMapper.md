# GaussBeanMapper
GaussBeanMapper is a tool for developer to copy between two objects and/or with custom convertor if two fields are different class type.

## How to use it
### mapping
- Like BeanUtils(in both Spring and Apache Common), we coud copy properties bewteen two objects only if we have same fields(same name, same type) what if they have different names?
suppose we have two objects
```java
public class Car {
    
    private String name;
    
    private int year;
    
    private String driver;
    
    // omit getter and setter methods
}
```
```java
public class CarEntity {

    private String name;
    
    private int year;
    
    private String driverName;
    
    // omit getter and setter methods
}
```
Now we need 'transfer' all values in `Car` to `CarEntity` but only have one field with different names(Dam it). With `GaussBeanMapper`, you don't worry about this problem. What we have to do is:
```java
@Mapper(target = CarEntity.class)
public class Car {
    
    private String name;
    
    private int year;
    
    @FieldMapping(scope = CarEntity.class, fieldNames = "driverName")
    private String driver;
    
    // omit getter and setter methods
}
```
to add two annotations --- `@Mapper` and `@FieldMapping`. All set!
```java
// have myCar instance with required values
CarEntity carEntity = GaussBeanMapper.mapping(mycar,CarEntity.class);
```
### custom convertor
- We already known how to copy properties if names are different. What if we have different types?
suppose we have an enum class
```java
public enum Owner {
    PRIVATE("private"),
    CORPORATION("corporation");


    private String desc;

    Owner(String desc) {
        this.desc = desc;
    }

    public static Owner convert(String description) {
        Owner[] owners = values();
        for (Owner owner : owners) {
            if (owner.getDesc().equals(description)) {
                return owner;
            }
        }

        return null;
    }

    public String getDesc() {
        return desc;
    }
}
```
and another Car series object
```java
public class CarDTO {
    
    private String name;
    
    private int year;
    
    private Owner owner;
    
    // omit getter and setter methods
}
```
Importantly, we wish to convert 'driver' to 'owner' if driver is 'private'. Now we need to tell `GaussBeanMapper` a convertor
```java
@Mappers({
        @Mapper(target = CarDTO.class),
        @Mapper(target = CarEntity.class)}
)
public class Car {
    
    private String name;
    
    private int year;
    
    @Mappings({
            @FieldMapping(scope = CarEntity.class,fieldNames = "driverName"),
            @FieldMapping(scope = CarDTO.class, fieldNames = "owner",
             processor = CarInnerConvertor.class,
                    tag = "owner")}
    )
    private String driver;
    
    // omit getter and setter methods
    
    @GaussConvertor
    interface CarInnerConvertor extends GaussCustomConvertor{

        @GaussConvertor.Role(tag = "owner")
        GaussConversion<String, Owner> owner = (s, d) -> Owner.convert(s);
    }
}
```
```java
// one time config all be set
CarDTO carDto = GaussBeanMapper.mapping(myCar, CarDTO.class);
```
- use `@Mappers` to declare two or more mapper targets(as well as `@Mappings`)
- `processor` that  tells `GaussBeanMapper` which convertor is needed and `tag` that tells `GaussBeanMapper` which function is to use for conversion are both required for two fields that have different types
- `@GaussConvertor` will be driven by Gauss Engine if the interface is a 'convertor' with conversion function(s).
- Yes, you only need to declare conversion function within `@GaussConvertor`(convertor ***must*** be an interface but inner class is optional, you may define your convertor anywhere in your project)
- More importantly, the value of tag(in `FieldMapping`) should be as the same as `@GaussConvertor.Role`'s tag
- Sorry, we have to `extends GaussCustomConvertor` when we declare a convertor driven by Gauss engine

### register
HELP! the object is only readable and how can I annotate `@Mapper` to this class. Calm down, Gauss Engine has already considered that situation.  First and foremost, `GaussBeanMapper` is a Bi-direction copy tool(by default) as long as you have one feild mapping for each one(`@FieldMapping`'s fieldNames got only one value) if both files are only readable, you also may register a 'temporary' mapping strategy(every time you reload your project have to do it again) to `GaussBeanMapper`
- you need to prepare three parameters
    - source class: the object you need to map from
    - target class: the object you need to map to
    - Map<String, String[]> fieldMaps: which field in source class needs to be mapped to field(s) in targe class(alias for `@FieldMapping`)  

Once you are done, you need to: 
```java
GaussBeanMapper.register(sourceClass, targetClass, fieldMaps);
```
### Importance
- If fields are totally same, you don't have to do all of this configuration. Directly use `GuassBeanMapper` like we used to do with `BeanUtils`