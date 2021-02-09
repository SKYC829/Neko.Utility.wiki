## EnumUtil
<p id="Top">a project for convert string to an enum type quickly</p>

***
## Properties
 > None

## Methods
<details>
<summary>Unfold</summary>

 > object Convert(Type,string,object) // Converts an object to an enum,will return default value if object can't convert  
 >   
 > object Convert(Type, string) // Converts an object to an enum  
 >   
 > TResult Convert<TResult>(string,TResult) // Converts an object to an enum,will return default value if object can't convert  
 >   
 > TResult Convert<TResult>(string) // Converts an object to an enum  
</details>

## How to use it?
<details>
<summary>View CSharp Code</summary>

### defined enum struct TestEnum
``` C#
    enum TestEnum
    {
        FlagA,
        FlagB
    }
```
### Use EnumUtil
``` C#
        /// <summary>
        /// Convert to an enum quickly
        /// </summary>
        static void EnumExample()
        {
            Console.WriteLine(EnumUtil.Convert<TestEnum>("1"));
            /*
             * Console window possible output like this example:
             * FlagB
             */
        }
```
</details>

[Back to Top](#Top)  
[Back to Home](https://github.com/SKYC829/Neko.Utility/wiki)