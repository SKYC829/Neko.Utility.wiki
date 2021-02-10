## XmlUtil
<p id="Top">a project for xml document operation</p>

***
## Properties
 > None

## Methods
<details>
<summary>Unfold</summary>

 > byte[] ToXml(object) // Serializes an object to xml document, it must be public if the object is class  
 >   
 > object FromXml(Stream,Type) // Deserialize a byte array to an object  
 >   
 > bool IsEmpty(XmlNodeList) // Verifies a xml node list is null or empty  
 >   
 > XmlElement GetElement(XmlNode, string, string) // Gets a xml element by specified attribute  
 >   
 > IEnumerable<XmlElement> GetElementsByTag(XmlNode, params string[]) // Returns all xml element containing the specified tag  
 >   
 > XmlElement GetElementByTag(XmlNode, string) // Returns the first xml element which containing the specified tag  
 >   
 > void Set(XmlElement, string, object) // Sets xml element specific attribute value  
 >   
 > string Get(XmlElement, string) // Gets the specified attribute value from a xml element
</details>

## How to use it?
<details>
<summary>View CSharp Code</summary>

### Defined class TestClassA
``` C#
    public class TestClassA
    {
        public int Id { get; set; }

        public string AName { get; set; }
    }
```
### Use XmlUtil
``` C#
        /// <summary>
        /// Some XmlUtil's example
        /// </summary>
        static void XmlExample()
        {
            // instance TestClassA
            TestClassA classA = new TestClassA();
            classA.Id = 1024;
            // serialize to xml
            string xmlstr = XmlUtil.ToXmlString(classA);
            Console.WriteLine(xmlstr);
            // defined a xml document and load serialized xml string
            XmlDocument document = new XmlDocument();
            document.LoadXml(xmlstr);
            var element = XmlUtil.GetElementByTag(document.DocumentElement, "Id");
            Console.WriteLine(element.InnerText);
            Console.WriteLine(XmlUtil.Get(document.DocumentElement, "xmlns:xsd"));
        }
```
</details>

[Back to Top](#Top)  
[Back to Home](https://github.com/SKYC829/Neko.Utility/wiki)