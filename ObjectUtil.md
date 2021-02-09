## ObjectUtil
<p id="Top">a project for object convert,get value from object or set object property value</p>

***
## Properties
 > None

## Methods
<details>
<summary>Unfold</summary>

 > bool TypeEquals(Type,string) // Compares a type and a type full name   is equal
 >   
 > bool TypeEquals(Type,Type) // Compares two type is equal  
 >   
 > bool IsEmpty(object) // Determines whether an object is empty  
 >   
 > bool IsAssignableTo(Type,object) // Determines whether an instance of a specified type can be assigned to an instance of the current type  
 >   
 > IList<T> ConvertList<T>(IList) // Converts an unknown-type list to a list with specified type,will use item default value if item can't convert to specified type  
 >   
 > object WriteTo(object,object) // Converts an object to another object(tips: just like a lite automapper)  
 >   
 > TObject Convert<TObject>(object,TObject) // Converts an object to another object(tips: just like a lite automapper)  
 >   
 > TObject Convert<TObject>(object) // Converts an object to another object(tips: just like a lite automapper)  
 >   
 > object Get(object,string) // Gets a specified property or field value from an object  
 >   
 > void Set(Type,object,string,object) // Sets the attribute or field value specified by the object  
</details>

## How to use it?
<details>
<summary>View CSharp Code</summary>
### defined class TestClassA and TestClassB
``` C#
    class TestClassA
    {
        public int Id { get; set; }

        public string AName { get; set; }
    }

    class TestClassB
    {
        public int Id { get; set; }

        public string BName { get; set; }
    }
```
### Use ObjectUtil
``` C#
        /// <summary>
        /// Some ObjectUtil's example
        /// </summary>
        static void ObjectExample()
        {
            // defined an arraylist
            ArrayList arrayList = new ArrayList();
            arrayList.Add(1);
            arrayList.Add(false);
            arrayList.Add(0);
            // converts the arraylist to list<bool>
            List<bool> boolList = ObjectUtil.ConvertList<bool>(arrayList).ToList();
            foreach (var item in boolList)
            {
                Console.Write("{0} , ", item);
            }
            Console.WriteLine();
            // instances TestClassA and TestClassB
            TestClassA classA = new TestClassA() { Id = 1024, AName = Guid.NewGuid().ToString() };
            TestClassB classB = new TestClassB();
            // gets a property's value from a object
            Console.WriteLine(ObjectUtil.GetString(classA, "AName"));
            // sets a value to classB's BName property
            ObjectUtil.Set(classB, "BName", "I'm ObjectUtil.Set");
            // write classA's properties into classB,only have same name's property can write
            ObjectUtil.WriteTo(classA, classB);
            Console.WriteLine(classB.Id);
            Console.WriteLine(classB.BName);
            /*
             * Console window possible output like this example:
             * True , False , False ,
             * 44c259b9-49cd-4934-99e0-f84d3cbdd358
             * 1024
             * I'm ObjectUtil.Set
             */
        }
```

</details>


[Back to Top](#Top)  
[Back to Home](https://github.com/SKYC829/Neko.Utility/wiki)