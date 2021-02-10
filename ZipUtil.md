## ZipUtil
<p id="Top">a project for zip archive operation or zip byte array</p>

***
## Events
 > CompressDelegateCode OnCompress  
 > CompressDelegateCode OnDecompress  

## Properties
 > IEnumerable<FileSystemInfo> ZipStore  

## Methods
<details>
<summary>Unfold</summary>

 > void Add(FileSystemInfo) // Adds a file or directory in to zip list  
 >   
 > void Remove(FileSystemInfo) // Removes a file or directory from the zip list  
 >   
 > void Compress(string,string) // Compress zip list to a zip archive  
 >  
 > void Decompress(string,string,string) // Decompress a zip archive to specified directory  
 > 
 > byte[] Compress(byte[]) // Compress byte array  
 >  
 > byte[] Decompress(byte[]) // Decompress byte array
</details>

## How to use it?
<details>
<summary>View CSharp Code</summary>

 Using namespace > Neko.Utility; // CompressDelegateCode is in here  
 Using nuget dll > ICSharpCode.SharpZipLib.dll  
 ``` C#
        /// <summary>
        /// Some ZipExecute's example
        /// </summary>
        static void ZipExample()
        {
            // instance a zipexecute
            ZipExecute execute = new ZipExecute();
            execute.AddFile("barcode.bmp");
            execute.AddFile("logoQrcode.jpg");
            execute.AddFile("qrcode.png");
            execute.Compress("a.zip", "123456");
            string str = @"人之初，性本善。性相近，习相远。苟不教，性乃迁。教之道，贵以专。昔孟母，择邻处。子不学，断机杼。窦燕山，有义方。教五子，名俱扬。养不教，父之过。教不严，师之惰。子不学，非所宜。幼不学，老何为。玉不琢，不成器。人不学，不知义。为人子，方少时。亲师友，习礼仪。香九龄，能温席。孝于亲，所当执。融四岁，能让梨。弟于长，宜先知。首孝悌，次见闻。知某数，识某文。一而十，十而百。百而千，千而万。三才者，天地人。三光者，日月星。三纲者，君臣义。父子亲，夫妇顺。曰春夏，曰秋冬。此四时，运不穷。曰南北，曰西东。此四方，应乎中。曰水火，木金土。此五行，本乎数。十干者，甲至癸。十二支，子至亥。曰黄道，日所躔。曰赤道，当中权。";
            byte[] data = Encoding.UTF8.GetBytes(str);
            Console.WriteLine(data.Length);
            byte[] data1 = execute.Compress(data);
            Console.WriteLine(data1.Length);
            Console.WriteLine(Encoding.UTF8.GetString(execute.Decompress(data1)));
        }
 ```
</details>

[Back to Top](#Top)  
[Back to Home](https://github.com/SKYC829/Neko.Utility/wiki)