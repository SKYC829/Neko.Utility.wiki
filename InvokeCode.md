## InvokeCode
 <p id="Top">a project for follow the sequence execute delegate code</p>

***
## Properties
 > IEnumerable&lt;Delegate&gt; CodeStacks // The delegate code sequence  
 > bool IsBreak // A flag means break the loop execute or not, if true will break the loop execute  
 > bool IsFinaly // A flag means current delegate code is the last one in the sequence or not

## Methods
 > void Add(Delegate) // Adds a delegate code to the end of code sequence  
 >  
 > void Shift(Delegate) // Inserts a delegate code to the top of code sequence  
 >  
 > void Insert(int,Delegate) // Inserts a delegate code into the code sequence at the specified index  
 >  
 > int IndexOf(Delegate) // Searches for the specified delegate code and return the zero-based index of the first occurrence within the code sequence  
 >  
 > Delegate ElementAt(int) // Returns the delegate code at a specified index in a sequence  
 >  
 > void RemoveAt(int) // Removes the delegate code at a specified index in a sequence  
 >  
 > void Remove(Delegate) // Removes the first occurrence of a specific delegate code from the code sequence  
 >  
 > void Clear() // Removes all delegate code from the code sequence  
 >  
 > Task ExecuteNextAsync() // Execute the first delegate code in the sequence asynchronously  
 >  
 > Task ExecuteAsync() // Loop execute the delegate code in the sequence asynchronously  
 >  
 > void ExecuteNext() // Execute the first delegate code in the sequence  
 >  
 > void Execute() // Loop execute the delegate code in the sequence  
## How to use?
<details>
<summary>View CSharp Code</summary>

Using namespace > Neko.Utility.Common;
``` C#

static void Main(string[] args)
{
    // Init a InvokeCode object
    InvokeCode invoker = new InvokeCode(); 
    //add methodA and methodB into delegate code sequence
    invoker.Add(PrintHello);
    invoker.Add(PrintName);
    // loop execute the delegate code sequence and observed the console output
    invoker.Execute();
    // Use Console.ReadLine() to suspend the console window in linux
    Console.ReadLine(); 
    /*
     * Console window possible output like this example:
     * Hello $YOUR MACHINENAME$
     */
}

//defined a methodA
static void PrintHello()
{
    Console.Write("Hello");
}

//defined a methodB
static void PrintName()
{
    Console.write(Enviroment.MachineName);
}
```
</details>

[Back to Top](#Top)  
[Back to Index](https://github.com/SKYC829/Neko.Utility/wiki/Neko.Utility-Index)  
[Back to Home](https://github.com/SKYC829/Neko.Utility/wiki)