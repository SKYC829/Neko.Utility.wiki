## RegularUtil
<p id="Top">a project for regular expression comparison</p>

***
## References
 > RegularDefaults

## Properties
 > None

## Methods
<details>
<summary>Unfold</summary>

 > bool VerifyIsMatch(string,string) // Verifies a string is match the specified regular expression  
 >   
 > string Get(string,string) // Gets the first string of a document, which is match the specified regular expression  
 >   
 > IEnumerable<string> GetAll(string,string) // Returns all string which is match the specified regular expression from a document
</details>

## How to use it?
<details>
<summary>Unfold</summary>

### Using namespace > Neko.Utility // RegularDefaults is in here
``` C#
string str = "123456@gmail.com"
Console.WriteLine(RegularUtil.VerifyEmail(str));
Console.WriteLine(RegularUtil.VerifyIsMatch(str,RegularDefaults.EMAIL));
```
</details>

## Remarks
 * RegularUtil.VerifyPhone(string) only supports the China Phone number  
 * RegularUtil.VerifyIDCard(string) only supports the China IdCard (Include the length of 15 and 18)  
 * RegularUtil.VerifyIDCardStrong(string) will verifies the IdCard number by standard [GB11643-1999](http://www.gb688.cn/bzgk/gb/newGbInfo?hcno=080D6FBF2BB468F9007657F26D60013E)  


[Back to Top](#Top)  
[Back to Home](https://github.com/SKYC829/Neko.Utility/wiki)