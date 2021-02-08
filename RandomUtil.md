## RandomUtil
<p id="Top">a project for random generate number or random draw object</p>

***
## Properties
 > None

## Methods
<details>
<summary>Unfold</summary>

 > int[] Next(Random,int,bool) // Random generates a number array, the item of array will have repeat if canRepeat is true  
 >  
 > int[] Next(int,bool) // Random generates a number array, the item of array will have repeat if canRepeat is true  
 >  
 > string GenerateRandomNo(int) // Random generates a string with specified length.  
 >  
 > TItem Draw<TItem>(IDictionary<TItem,double>,int) // Returns the first few item with the largest weight according to the dictionary  
 >  
 > TItem[] Draw<TItem>(IList<TItem>,IList<double>,int) // Randomly return the first few item in a set of objects according to the weight  
 >  
 > TItem[] Draw<TItem>(IList<TItem>,int) // Randomly return the first few item in a set of objects
</details>

## How to use it?
<details>
<summary>View CSharp Code</summary>

``` C#
        /// <summary>
        /// Generate RandomNo and Number array
        /// </summary>
        static void RandomExample()
        {
            // generate a string of length 14
            Console.WriteLine(RandomUtil.GenerateRandomNo(14));
            // randomly generate a number array
            int[] array = RandomUtil.Next(10);
            foreach (int item in array)
            {
                Console.Write("{0} , ", item);
            }
            Console.WriteLine();
            // defined a gift list
            List<string> gifts = new List<string>()
            {
                "Cookie",
                "Cake",
                "hot dog",
                "Iphone xxx",
                "Sword in the Stone",
                "Lamborghini"
            };
            // defined the weights of gift
            List<double> weights = new List<double>()
            {
                1, // cookie's weights
                0.85, // hot dog's weights
                0.3, // cake's weights
                0.01, // iphone xxx's weights
                0.005, // sword in the stone's weights
                0.001 // lamborghini's weights
            };
            // randomly return the first three item of gift
            string[] results = RandomUtil.Draw<string>(gifts, weights, 3);
            foreach (string gift in results)
            {
                Console.Write("{0} , ", gift);
            }
            /*
             * Console window possible output like this example:
             * 11119076641848
             * 2 , 7 , 9 , 11 , 12 , 10 , 3 , 8 , 4 , 16 ,
             * Cookie , Lamborghini , hot dog ,
             */
        }

```

</details>

[Back to Top](#Top)  
[Back to Home](https://github.com/SKYC829/Neko.Utility/wiki)