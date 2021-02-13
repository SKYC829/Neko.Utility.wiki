## NekoLog
<p id="Top">a project for log log to file</p>

***
## Interfaces
 > INekoLogger // inherit from Microsoft.Extensions.Logging.ILogger

## Properties
 > LogLevel // will skip to log to file if loglevel small than this  
 > RecordMinimunInterval // will skip to log to file if log round trip time less than this  

## Methods
<details>
<summary>INekoLogger&LogDate</summary>

 > void CommitTrace(string, params object[]) // logs a trace log  
 >   
 > void CommitInformation(string, params object[]) // logs a information log  
 >   
 > void CommitWarning(string, params object[]) // logs a warning log  
 >   
 > void CommitException(string, params object[]) // logs a exception log  
 >   
 > void CommitException(Exception) // logs a exception log  
 >   
 > void CommitDebug(string, params object[]) // logs a debug log  
 >   
 > void Commit() // caculates the round trip time  
 >   
 > void WriteLog() // call LogUtil thread to output log to file
</details>

<details>
<summary>LogUtil</summary>

 > void WriteDebug(string, params object[]) // logs a debug log  
 >   
 > void WriteException(string, params object[]) // logs a exception log  
 >   
 > void WriteException(string,Exception) // logs a exception log  
 >   
 > void WriteInformation(string, params object[]) // logs a information log  
 >   
 > void WriteTrace(string, params object[]) // logs a trace log  
 >   
 > void WriteWarning(string, params object[]) // logs a warning log  
 >   
 > void WriteLog(LogLevel,string,Exception) // logs a specific Log Level log
</details>

## How to use it?
<details>
<summary>View CSharp Code</summary>

``` C#
        /// <summary>
        /// use nekolog to print log
        /// </summary>
        static void LogExample()
        {
            // instance a logdate object
            LogDate logDate = new LogDate("i'm category title");
            // use commit* to add log to log queue
            logDate.CommitDebug("I'm debug");
            logDate.CommitException("You have exception");
            // use writelog to output log file
            logDate.WriteLog();
            // or you can use logutil
            LogUtil.WriteWarning("LogUtil is same as logdate,but logutil will not print console log");
            // you also can use IServiceCollection.AddNekoLog() to use nekolog in asp.netcore
        }
```
</details>