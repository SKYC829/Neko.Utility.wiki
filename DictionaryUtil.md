## DictionaryUtil
<p id="Top">a project for get value from dictionary or parse object to dictionary</p>

***
## Properties
 > None

## Methods
<details>
<summary>Unfold</summary>

 > TValue Get<TKey,TValue>(IDictionary<TKey,TValue>,TKey) // Gets a key's value from a dictionary  
 >   
 > TValue Get<TValue>(IDictionary<string,TValue>,string) // Gets a key's value from a dictionary  
 >   
 > IDictionary Parse(object) // Parse an object to a dictionary  
 >   
 > List<KeyValuePair<TKey,TValue>> Sort<TKey,TValue>(IDictionary<TKey,TValue>) // Sort the dictionary items in positive order according to the value of the dictionary  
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
### Use DictionaryUtil
``` C#
        static void DictionaryExample()
        {
            // defined a dictionary
            Dictionary<string, object> dic = new Dictionary<string, object>();
            dic.Add("string", "i'm string");
            dic.Add("int", 64);
            dic.Add("bool", false);
            // gets the specified key's value
            Console.WriteLine(DictionaryUtil.Get<object>(dic, "string"));
            Console.WriteLine(DictionaryUtil.Get<object>(dic, "int"));
            Console.WriteLine(DictionaryUtil.Get<object>(dic, "bool"));
            // instances TestClassA
            TestClassA classA = new TestClassA();
            classA.Id = 1024;
            // parse TestClassa's instance to dictionary
            IDictionary<object,object> parseResult = (IDictionary<object, object>)DictionaryUtil.Parse(classA);
            foreach (KeyValuePair<object,object> item in parseResult)
            {
                Console.WriteLine("{0}:{1}", item.Key, item.Value);
            }
            /*
             * Console window possible output like this example:
             * i'm string
             * 64
             * False
             * Id:1024
             */
        }
```
</details>


[Back to Top](#Top)  
[Back to Home](https://github.com/SKYC829/Neko.Utility/wiki)