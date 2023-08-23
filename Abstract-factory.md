# Definitions #
1. Provide an interface for creating families of related or dependent objects without specifying their concrete classes.
2. A pattern for the creation of objects belonging to a family of classes. The specific object is determined at runtime.

# Example #
### Interfaces ###
```c#
public interface ISmartPhone { }

public interface INormalPhone { }

public interface IMobilePhoneFactory
{
    ISmartPhone GetSmartPhone();
    INormalPhone GetNormalPhone();
}
```

### Concrete Classes ###
```c#
public class G8ThinQ : ISmartPhone
{
    public override string ToString()
    {
	return "LG G8 ThinQ Smart Phone";	
    }
}

public class Flip442G : INormalPhone
{
    public override string ToString()
    {
        return "LG 442G Flip Phone";	
    }
}
		
public class LGPhoneFactory : IMobilePhoneFactory
{
    public ISmartPhone GetSmartPhone()
    {
        return new G8ThinQ();	
    }
	
    public INormalPhone GetNormalPhone()
    {
	return new Flip442G();
    }		
}
```

### Client ###
```c#
public class Program
{
    public static void Main()
    {
        IMobilePhoneFactory lgMobilePhoneFactory = new LGPhoneFactory();  
   
        Console.WriteLine(lgMobilePhoneFactory.GetSmartPhone());  
        Console.WriteLine(lgMobilePhoneFactory.GetNormalPhone());        
    }
}
```

# Live demo #
https://dotnetfiddle.net/UgflZW