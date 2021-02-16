## EmailUtil
<p id="Top">a project for send email</p>

***

## Properties
 > string SenderNickName  
 > string MailTitle  
 > IEnumerable<string> Receivers  
 > IEnumerable<FileInfo> Attachments  

## Methods
<details>
<summary>Unfold</summary>

 > void AddReceiver(params string[]) // adds receiver to receiver list  
 >   
 > void AppendMessage(string,params object[]) // appends message to email body  
 >   
 > void AddAttachment(FileInfo) // adds a file to attachment list  
 >   
 > void AddAttachments(params string[]) // adds files to attachment list  
 >   
 > void Send(string,string,bool) // sends a email to all receiver  
</details>

## How to use it?
<details>
<summary>View CSharp Code</summary>

``` C#
        static void EmailExample()
        {
            // instance an EmailUtil
            EmailUtil email = new EmailUtil("$YOUR EMAIL ADDRESS$", "This is a test email");
            // add attachments
            email.AddAttachments("qrcode.png");
            // append email body
            email.AppendMessage("Hello Neko !");
            // add receiver
            email.AddReceiver("$YOUR RECEIVER EMAIL ADDRESS$");
            #region OPTIONAL
            email.SenderNickName = "NickName";
            email.MailTitle = "will overwrite construct parameter if you set a title in here";
            #endregion
            // send email
            email.Send("$YOUR EMAIL SERVER PASSWORD$");
        }
```
</details>

[Back to Top](#Top)  
[Back to Home](https://github.com/SKYC829/Neko.Utility/wiki)