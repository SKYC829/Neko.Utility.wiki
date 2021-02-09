## StringUtil
<p id="Top">a project for string operation</p>

***
## References
 > CompareResult

## Properties
 > None

## Methods
<details>
<summary>Unfold</summary>

 > bool SafeEquals(string,string,bool) // Compares two string is equal  
 >   
 > bool SafeEquals(object,object,bool) // Converts two object to string and compare its string is equal  
 >   
 > string GetTimeStamp(DateTime) // Gets the unix timestamp of a datetime  
 >  
 > string GetTimeStamp() // Gets the unix timestamp of now  
 >   
 > DateTime GetTimeStamp(string) // Converts a unix timestamp to datetime  
 >  
 > string GetGUID() // Returns a guid string of type N  
 >   
 > DateTime GetDayStart(DateTime) // Gets a start time of day  
 >   
 > DateTime GetDayEnd(DateTime) // Gets a end time of day
 >  
 > CompareResult CompareDate(DateTime,DateTime) // Compares two day is equal  
 >   
 > CompareResult CompareTime(DateTime,DateTime) // Compares two time is equal  
 >   
 > TResult GetValueType<TResult>(object) // Convert an object to specified valuetype  
 >  
 > object Get(Type,object) // Convert an object to specified type
</details>

## How to use it?
<details>
<summary>View CSharp Code</summary>

Using namespace > Neko.Utility; // CompareResult is in here

``` C#
        /// <summary>
        /// Some StringUtil's example
        /// </summary>
        static void StringExample()
        {
            // gets the start time of the day 
            Console.WriteLine(StringUtil.GetDayStart(DateTime.Now));
            // gets the end time of the day
            Console.WriteLine(StringUtil.GetDayEnd(DateTime.Now));
            // defined today and tomorrow
            DateTime dateA = DateTime.Today;
            DateTime dateB = DateTime.Today.AddDays(1);
            // compare tomorrow and today
            Console.WriteLine(StringUtil.CompareDate(dateB, dateA));
            // compare the start time of tomorrow and today
            Console.WriteLine(StringUtil.CompareTime(dateB, dateA));
            // convert a string to bool
            Console.WriteLine(StringUtil.GetBoolean("no"));
            Console.WriteLine(StringUtil.GetBoolean("是"));
            /*
             * Console window possible output like this example:
             * 2021/2/8 00:00:00
             * 2021/2/8 23:59:59
             * Big
             * Equals
             * False
             * True
             */
        }
```
</details>

[Back to Top](#Top)  
[Back to Home](https://github.com/SKYC829/Neko.Utility/wiki)