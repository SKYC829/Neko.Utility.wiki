## QbCodeUtil
<p id="Top">a project for generate qrcode or barcode quickly</p>

***
## Properties
 > None

## References
 > QbCodeConfiguration

## Methods
<details>
<summary>Unfold</summary>

 > Bitmap GenerateQrCode(string,Bitmap,QbCodeConfiguration) // Generates a qrcode and if logo bitmap is not null will auto draw a logo on the center of qrcode  
 >  
 > Bitmap GenerateQrCode(string,string,QbCodeConfiguration) // Generates a qrcode and if logo file is not null and logo file is exists will auto draw a logo on the center of qrcode  
 >  
 > Bitmap GenerateQrCode(string,QbCodeConfiguration) // Generates a qrcode without logo  
 >  
 > Bitmap DrawLogo(Bitmap,BitMatrix,Bitmap,QbCodeConfiguration) // Draws a logo into a qrcode, if logo bitmap is null will return origin qrcode bitmap  
 >  
 > Bitmap GenerateBarCode(string,QbCodeConfiguration) // Generates a barcode  
 >  
 > string ReadCode(string,string) // Decodes a qrcode or barcode with specifid charset,if code image file is null or isn't exists will return null  
 >  
 > string ReadCode(Bitmap,string) // Decodes a qrcode or barcode with specifid charset,if code bitmap is null will throw an exception  
</details>

## How to use it?
<details>
<summary>View CSharp Code</summary>

Using namespace > Neko.Utility; // QbCodeConfiguration is in here  
Using namespace > Neko.Utility.Common;  
Using nuget dll > System.Drawing.Common; // Use Bitmap in NetCore  
Using nuget dll > ZXing.Net.dll;  
Using nuget dll > ZXing.Net.Bindings.Windows.Compatibility; // Contains a default barcodeformat  

``` C#

        /// <summary>
        /// Generate QrCode and QbCode
        /// </summary>
        static void QbCodeExample()
        {
            //defined logo file
            string logoFile = "../../../../Resources/Gizmos_Star.png";
            //generate a qrcode with logo
            Bitmap logoQrCode = QbCodeUtil.GenerateQrCode("https://github.com/SKYC829/Neko.Utility", logoFile); // If QbCodeConfiguration is null will use default configuration
            logoQrCode.Save("logoQrcode.jpg", ImageFormat.Jpeg);
            Console.WriteLine(new FileInfo("./logoQrcode.jpg").FullName);
            //generate a qrcode without logo
            Bitmap qrcode = QbCodeUtil.GenerateQrCode("https://github.com/SKYC829/Neko.Utility");
            qrcode.Save("qrcode.png", ImageFormat.Png);
            Console.WriteLine(new FileInfo("./qrcode.png").FullName);
            //generate a barcode
            Bitmap barcode = QbCodeUtil.GenerateBarCode("1024-2048-4096); // barcode not recommand set a large content because it will not be deceted by code scanner
            barcode.Save("barcode.bmp", ImageFormat.Bmp);
            Console.WriteLine(new FileInfo("./barcode.bmp").FullName);
            //decode
            Console.WriteLine(QbCodeUtil.ReadCode("./logoQrcode.jpg"));
            Console.WriteLine(QbCodeUtil.ReadCode("./qrcode.png"));
            Console.WriteLine(QbCodeUtil.ReadCode("./barcode.bmp"));
            /*
             * Console window possible output like this example:
             * $YourDir$\logoQrcode.jpg
             * $YourDir$\qrcode.png
             * $YourDir$\barcode.bmp
             * https://github.com/SKYC829/Neko.Utility
             * https://github.com/SKYC829/Neko.Utility
             * 1024-2048-4096
             */
        }

```
 ### Example preview  
 * barcode example:  
 ![barcode example](https://upload.cc/i1/2021/02/08/IYgML8.bmp)  
 * logo qrcode example:  
 ![logoqrcode example](https://upload.cc/i1/2021/02/08/Pb6Ad4.jpg)  
 * qrcode example:  
 ![qrcode example](https://upload.cc/i1/2021/02/08/9EMUNi.png)  

</details>

[Back to Top](#Top)  
[Back to Home](https://github.com/SKYC829/Neko.Utility/wiki)