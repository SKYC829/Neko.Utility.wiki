## SerializeUtil
<p id="Top">a project for serialize object</p>

***
## Properties
 > None

## Methods
<details>
<summary>Unfold</summary>

 > byte[] ToBinary(object) // Serializes an object to a binary byte array  
 >   
 > object FromBinary(Stream) // Deserializes a binary byte array to an object  
 >   
 > object FromBinary(byte[]) // Deserializes a binary byte array to an object  
 >   
 > T FromBinary<T>(byte[]) // Deserializes a binary byte array to an object and convert to a specified object  
 >   
 > string ToJson(object) // Serializes an object to a json string  
 >   
 > object FromJson(string) // Deserializes a json string to an object  
 >   
 > T FromJson<T>(string) // Deserializes a json string to an object and convert to a specified object  
 >   
 > object GetJsonValue(string,string) // Gets a key's value from a json string  
 >   
 > T GetJsonValue<T>(string,string) // Gets a key's value from a json string and convert to a specified object
</details>

## How to use it?
<details>
<summary>View CSharp Code</summary>

### defined class TestClassA and mark Serializable attribute
``` C#
    [Serializable] // if use SerializeUtil.ToBinary whitout SerializableAttribute, Serializer will throw an exception
    class TestClassA
    {
        public int Id { get; set; }
    }
```
### Use SerializeUtil
``` C#
        /// <summary>
        /// serialize object
        /// </summary>
        static void SerializeExample()
        {
            TestClassA classA = new TestClassA();
            classA.Id = 1024;
            var bytes = SerializeUtil.ToBinary(classA);
            Console.WriteLine(Convert.ToBase64String(bytes));
            classA.Id = 4096;
            var json = SerializeUtil.ToJson(classA);
            Console.WriteLine(json);
            var newClassA = SerializeUtil.FromBinary<TestClassA>(bytes);
            Console.WriteLine(newClassA.Id);
            newClassA = SerializeUtil.FromJson<TestClassA>(json);
            Console.WriteLine(newClassA.Id);
            /*
             * Console window possible output like this example:  
             * AAEAAAD/////AQAAAAAAAAAMAgAAAEVOZXRDb3JlRXhhbXBsZSwgVmVyc2lvbj0xLjAuMC4wLCBDdWx0dXJlPW5ldXRyYWwsIFB1YmxpY0tleVRva2VuPW51bGwFAQAAABlOZXRDb3JlRXhhbXBsZS5UZXN0Q2xhc3NBAQAAABM8SWQ+a19fQmFja2luZ0ZpZWxkAAgCAAAAAAQAAAs=  
             * {"Id":4096}  
             * 1024  
             * 4096  
             */
        }
```
</details>

[Back to Top](#Top)  
[Back to Home](https://github.com/SKYC829/Neko.Utility/wiki)