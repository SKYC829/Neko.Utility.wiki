## NetUtil
<p id="Top">a project for get net info</p>

***
## Properties
 > None

## Methods
<details>
<summary>Unfold</summary>

 > string GetIP() // gets localmachine ipv4 address  
 >   
 > string GetIP(string) // gets specified host net ipv4 address, will get local machine if host is null  
 >   
 > string GetNetIP() // gets local machine net ipv4 address  
 > 
 > PingReply Ping(string,int) // returns the ping info between of local machine and specified host  
 > 
 > int Ping(string) // gets the ping between of local machine and specified host  
 >  
 > int Ping() // gets the ping between of local machine and [Baidu](https://www.baidu.com)
</details>

## How to use it?
<details>
<summary>View CSharp Code</summary>

``` C#
        static void NetExample()
        {
            Console.WriteLine(NetUtil.GetIP());
            Console.WriteLine(NetUtil.GetIP("https://github.com"));
            Console.WriteLine(NetUtil.GetNetIP());
            Console.WriteLine(NetUtil.Ping());
        }
```
</details>

[Back to Top](#Top)  
[Back to Home](https://github.com/SKYC829/Neko.Utility/wiki)