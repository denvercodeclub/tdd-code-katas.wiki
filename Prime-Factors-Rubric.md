### Exercise 1 - Prime Factors

_Note: This has already been completed in `src/prime-factors.js` and `test/prime-factors.spec.js` files. It can be
used as a reference_.

Write a function that will return an array of all the prime factors of any positive integer.

#### Reference

Remember that a prime factor is a positive integer that is only divisible by itself and `1`.

Examples:

1. `2` is only divisible by itself and `1`. The function would return `[2]`
1. `3` is only divisible by itself and `1`. The function would return `[3]`
1. `4` is divisible by `2` and `2`
    ```
        4
      2 * 2
    ```
    
    `2 * 2 = 4`. The function would return `[2, 2]`
1. `5` is not divisible by `2` or `3`, but only by itself. The function would return `[5]`
1. `6` is divisible by `2` and `3`
    ```
        6
      2 * 3
    ```

    `2 * 3 = 6`. The function would return `[2, 3]`
1. `10` is divisible by `2` and `5`
    ```
        10
      2 * 5
    ```

    `2 * 5 = 10`. The function would return `[2, 5]`
1. `12` is divisible by `2` and `6`. `6` is not a prime number, and is divisible by `2`
    ```
        12
      2 * 6
        2 * 3
    ```

    `2 * 2 * 3 = 12`. The function would return `[2, 2, 3]`
1. `100` is divisible by `2` and `50`. `50` is divisible by `2` and `25`, `25` is divisible by `5` and `5`
    ```
        100
      2 * 50
        2 * 25
          5 * 5
    ```

    `2 * 2 * 5 * 5 = 100`. The function would return `[2, 2, 5, 5]`

We have the rules, let's get started writing our tests before fleshing out our solution, keeping in mind to use the minimum amount of code necessary to make all the tests pass and refactoring as necessary (Red-Green-Refactor).

For each of the examples, create a function solving the kata in it's own file inside the `src/` directory. 
Assign it to `module.exports` so it can used in our test suite, which should reside in it's own file inside 
the `test/` directory.

`* set up files *`

Start by writing the canary test.

First test. It returns an empty array for 1. Should fail.

Start coding - Less about rushing to the finish line, more about paying attention to the workflow: Red-Green-Refactor and making the cycles as short as possible to make the test pass. As we add more tests, we'll have to extend our code to meet the exercise requirements.

* return empty array, make test pass *

Let's try 2. 

* write test, will fail *

* add logic to test for numbers greater than 1, return 2 *

Short cycles. Pretty inflexible, but it's the least amount of code. Once all tests are green, we can refactor.

Now 3.

* write test, will fail *

* add same logic as 2 for 3 above logic for 2 *

Great, back to green. Now 4. What are the prime factors? 2, 2

We can do the same logic for four, but... it's a lot of repeated code. Let's do some refactoring to get back to green. 

Instead of returning multiple times, let's add a variable `var primes`

```
function generate(number) {
   var primes = [];

   if (number > 3) {
      primes = [2, 2];
   }

   if (number > 2) {
      primes = [3];
   }

   if (number > 1) {
      primes = [2];
   }

   return primes;
}
```

* comment out test for four, refactor to: *

```
function generate(number) {
   var primes = [];

   //if (number > 3) {
   //   primes = [2, 2];
   //}

   if (number > 1) {
      primes.push(number);
   }

   return primes;
}
```

* turn fourth test back on *

Bring it back and figure out the fourth one. We can do an `else` statement, but that's still not practical. 

```
function generate(number) {
   var primes = [];

   if (number > 4) {
      primes = [2, 2];
   }

   else if (number > 1) {
      primes.push(number);
   }

   return primes;
}
```

Key here is using the modulus operator. 
`4 % 2 = 0` is 4 divided by 2 = 2 with 0 remaining.

```
function generate(number) {
   var primes = [];

   // Number provided is divisible by 2, so we can add it to our primes array
   if (number % 2 === 0) {
      primes.push(2);
   }

   elseif (number > 1) {
      primes.push(number);
   }

   return primes;
}
```

Still fails! Walk through code using 4 as a parameter.

```
function generate(number) {
   var primes = [];

   while (number % 2 === 0) {
      primes.push(2);
      number /= 2;
   }

   if (number > 1) {
      primes.push(number);
   }

   return primes;
}
```

Next test. 5? 5 for [5]. Works!

6? [2,3]

8? [2,2,2]

9? [3,3]. Fails! Why? Nothing in the `while` fires because 9 is not divisible by 2.

Extract 2 to a variable.

```
function generate(number) {
   var primes = [];
   var candidate = 2;

   while (number % candidate === 0) {
      primes.push(candidate);
      number /= candidate;
   }

   if (number > 1) {
      primes.push(number);
   }

   return primes;
}
```

Test is still failing, let's comment it out and refactor. Changes making now aren't breaking code.

* add another while look around the first, incrementing candidate by 1 after each iteration. *

```
function generate(number) {
   var primes = [];
   var candidate = 2;

   while (number > 1) {
      while (number % candidate === 0) {
         primes.push(candidate);
         number /= candidate;
      }

      candidate++;
   }

   if (number > 1) {
      primes.push(number);
   }

   return primes;
}
```

If not divisible by 2, then try 3... 4... 5... 

Check for being greater than 1 can now be removed. 

```
function generate(number) {
   var primes = [];
   var candidate = 2;

   while (number > 1) {
      while (number % candidate === 0) {
         primes.push(candidate);
         number /= candidate;
      }

      candidate++;
   }

   return primes;
}
```

Green! Turn test for 9 back on, should pass...

Let's try 100 - success! Looks like the algorithm works. Now we can do some refactoring.

++ is a giveaway to use a for loop. 

```
function generate(number) {
   var primes = [];

   for (var candidate = 2; number > 1; candidate++) {
      while (number % candidate === 0) {
         primes.push(candidate);
         number /= candidate;
      }
   }

   return primes;
}
```

Try? Green.

We can go a little further. Let's do another for-loop and consolidate a little more.

```
function generate(number) {
   var primes = [];

   for (var candidate = 2; number > 1; candidate++) {
      for (; number % candidate === 0; number /= candidate) {
         primes.push(candidate);
      }
   }

   return primes;
}
```

Disclaimer: Brevity is not always better than clarity.

Almost done - we did our positive tests, what about the negative tests and exception tests?

This function isn't returning a boolean, so we really only have positive tests. We do have rules to follow, so we can add some checks for those.

```
it('should return an array', function () {
    expect(primeFactors(100)).to.be.an('array');
  });

  it('should only accept positive numbers', function () {
      expect(primeFactors.bind(primeFactors, 1.4)).to.throw(Error);
  });

  it('should only accept integers', function () {
    expect(primeFactors.bind(primeFactors, -10)).to.throw(Error);
  });

  it('should only accept a parameter of type "number"', function () {
    expect(primeFactors.bind(primeFactors, 'string')).to.throw(TypeError);
  });
});
```

```
  ...

  if (isNaN(number)) {
    throw new TypeError('Invalid parameter: Only parameters of type "number" allowed');
  }

  if (number % 1 !== 0 || number < 0) {
    throw new Error('Invalid parameter: Only positive integers allowed');
  }

  ...
```


