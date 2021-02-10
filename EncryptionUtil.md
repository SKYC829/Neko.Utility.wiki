## EncryptionUtil
<p id="Top">a project for encrypts string or object</p>

***
## Properties
 > None

## Methods
<details>
<summary>Unfold</summary>

 > byte[] Encrypt(ICryptoTransform,byte[]) // Encrypts the byte array by a specified Crypto Transform  
 >   
 > byte[] EncryptAES(object,string) // Encrypts an object by AES  
 >   
 > object DeencryptAES(byte[],string) // Decrypt a encryped byte array to an object  
 >   
 > byte[] EncryptDES(object,string) // Encrypts an object by DES  
 >  
 > object DeencryptDES(byte[],string) // Decrypt a encryped byte array to an object  
 >   
 > string EncryptMD5(object) // Encrypts an object by MD5  
 >   
 > string EncryptSHA256(object) // Encrypts an object by SHA256  
 >   
 > string EncryptSHA1(object) // Encrypts an object by SHA1  
 >   
 > ValueTuple<string,string> GeneralRSAKey() // Generates a pair of RSA keys,item1 is private key and item2 is public key  
 >   
 > byte[] EncryptRSA(object,string) // Encrypts an object by RSA  
 >   
 > object DeencryptRSA(byte[],string) // Decrypt a encryped byte array to an object  
</details>

## How to use it?
<details>
<summary>View CSharp Code</summary>

``` C#
        /// <summary>
        /// Some EncryptUtil's example
        /// </summary>
        static void EncryptExample()
        {
            string str = "Hello World!";
            Console.WriteLine("AES:{0}",EncryptionUtil.EncryptAESString(str, "123456"));
            Console.WriteLine("DES:{0}", EncryptionUtil.EncryptDESString(str, "123456"));
            Console.WriteLine("MD5:{0}", EncryptionUtil.EncryptMD5(str));
            Console.WriteLine("Sha256:{0}", EncryptionUtil.EncryptSHA256(str));
            Console.WriteLine("Sha1:{0}", EncryptionUtil.EncryptSHA1(str));
            // auto generate a rsa key
            ValueTuple<string, string> rsaKey = EncryptionUtil.GeneralRSAKey();
            Console.WriteLine("RSA:{0}", EncryptionUtil.EncryptRSAString(str, rsaKey.Item1));
            /*
             * Console window possible output like this example:
             * AES:VlhgA6Ok+seQV+gKeH+5bw==
             * DES:Jz0pzlZpcRprwCCqW8Kk9g==
             * MD5:cf3672b6a37d42282548e845e5c5bce8
             * Sha256:86933b0b147ac4c010266b99004158fa17937db89a03dd7bb2ca5ef7f43c325a
             * Sha1:09db103cb6c920c817a39a62cc42f30d8ffdf3d1
             * RSA:JrJYYOUluEK0EEUzMhGWkstK3/Hxgf/mzXnrG6k7yOXnrO3AhdkI1ZYmSsdXnPlLGZkxV+l3VKMg8kakcN4PkmVLA1Uaqil1Ut/mlowu04DqlwkO5vHikH0branbCNXl4NB8uD29UK6pI/b5CJ5t0GmOcVi/y71HidbUVGWe9Bw=
             */
        }
```
</details>

[Back to Top](#Top)  
[Back to Home](https://github.com/SKYC829/Neko.Utility/wiki)