## HttpUtil
<p id="Top">a project for send a post or get request</p>

***
## Properties
 > int Timeout

## Methods
<details>
<summary>Unfold</summary>

 > string HttpGet(string,IDictionary<string,string>,string) // sends a get request to specified url with query parameter and specified charset  
 >   
 > static string HttpPost(string,IDictionary<string,string>,IDictionary<string,string>,IDictionary<string,FileInfo>,string) // sends a post request to specified url with query parameter,form data and attachments
</details>

## How to use it?
<details>
<summary>View CSharp Code</summary>

``` C#
        static void HttpExample()
        {
            var a = HttpUtil.HttpGet("https://www.google.com", null, "utf-8");
            Console.WriteLine(a);
        }
```
</details>

[Back to Top](#Top)  
[Back to Home](https://github.com/SKYC829/Neko.Utility/wiki)