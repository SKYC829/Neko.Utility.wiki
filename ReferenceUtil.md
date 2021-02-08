## ReferenceUtil
<p id="Top">a project for assembly references</p>

***
## Properties
 > None  

## Methods
<details>
<summary>Unfold</summary>

 > Assembly GetDefaultAssembly() // Gets the process executable in the default application domain. In other application domains, this is the first executable that was executed by System.AppDomain.ExecuteAssembly(string)  
 >  
 > Assembly GetAssemblyByName(string) // Gets an assembly by name  
 >  
 > Assembly GetAssemblyByDll(string) // Loads an assembly given its file name or path.  
 >  
 > Assembly GetAssembly(string) // Automatically get an assembly by name or load an assembly given its file name or path  
 >  
 > Type GetType(string) // Gets a type from an assembly by name  
 >  
 > Type GetType(Assembly string) // Gets a type from an assembly by name  
 >  
 > object Instantiate(string,params object[]) // Instances a object by it's constructor  
 >  
 > T Instantiate<T>(string, params object[]) // Instances a object by it's constructor and convert to specified type  
</details>

## How to use it?
<details>
<summary>View CSharp Code</summary>

### defined class TestClassA
``` C#
    class TestClassA
    {
        public int Id { get; set; }
    }
```
### Use ReferenceUtil
``` C#
        /// <summary>
        /// Assembly references
        /// </summary>
        static void ReferenceExample()
        {
            // gets current assembly
            var currentAss = ReferenceUtil.GetAssembly("NetCoreExample");
            if(currentAss != null)
            {
                Console.WriteLine(currentAss.FullName);
            }
            // gets TestClassA's type
            var type = ReferenceUtil.GetType(currentAss, "TestClassA");
            if(type != null)
            {
                Console.WriteLine(type.FullName);
            }
            // instances TestClassA and set Id = 1
            var instance = ReferenceUtil.Instantiate<TestClassA>(type.FullName);
            instance.Id = 1;
            Console.WriteLine(instance.Id);
            /*
             * Console window possible output like this example:
             * NetCoreExample, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null
             * NetCoreExample.TestClassA
             * 1
             */
        }

```
</details>

[Back to Top](#Top)  
[Back to Home](https://github.com/SKYC829/Neko.Utility/wiki)