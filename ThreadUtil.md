## ThreadUtil
<p id="Top">a project for run thread quickly</p>

***
## References
 > IntervalInfo

## Properties
 > None

## Methods
<details>
<summary>Unfold</summary>

 > void Sleep(int) // as same as Thread.Sleep(int)  
 >   
 > Thread RunThread(ExecuteCode) // run a thread and execute specified delegate code  
 >  
 > Thread RunThreadLoop(IntervalInfo) // loop run a thread and execute specified delegate code
</details>

## How to use it?
<details>
<summary>View CSharp Code</summary>

Using namespace > Neko.Utility; // IntervalInfo and ExecuteCode is in here  
``` C#
        static void ThreadExample()
        {
            ThreadUtil.RunThread(() =>
            {
                Console.WriteLine("I'm a thread");
            });
            IntervalInfo intervalInfo = new IntervalInfo();
            intervalInfo.ExecuteCode = () =>
            {
                Console.WriteLine("I'm a loop thread");
            };
            intervalInfo.Interval = 1000;
            ThreadUtil.RunThreadLoop(intervalInfo);
            IntervalInfo breakInfo = new IntervalInfo();
            breakInfo.ExecuteCode = () =>
            {
                if (Console.ReadKey().Key.Equals(ConsoleKey.Enter))
                {
                    intervalInfo.IsBreak = true;
                    Console.WriteLine("Thread is break");
                }
            };
            breakInfo.Interval = 50;
            Console.WriteLine("Press Enter to break");
            ThreadUtil.RunThreadLoop(breakInfo);
        }
```
</details>

[Back to Top](#Top)  
[Back to Home](https://github.com/SKYC829/Neko.Utility/wiki)