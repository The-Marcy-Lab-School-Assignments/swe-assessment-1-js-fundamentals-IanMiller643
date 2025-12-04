# Mod 1 Assessment - Short Response Section

Write your responses directly in this file. Follow markdown formatting guidelines.

---

## Section 1: Short Response

### Question 1
The following block of code throws a `referenceError`.
``` js
const react = (isReuben) => {
  if (isReuben) {
    let currentStatus = 'Everything is just fine';
  } else {
    let currentStatus = 'Time to panic.'
  }
  
  console.log(currentStatus);
}

react(true);
``` 
This happens because the `currentStatus` **variable** is being declared within the wrong **scope**. Variables that are declared with the `let` keyword have **block scope** which means when you try to access the variable outside of the `if else` statement, you'll be given a `referenceError`.

One way to fix the error:
```js
const react = (isReuben) => {
  let currentStatus = "";
  if (isReuben) {
    currentStatus = 'Everything is just fine';
  } else {
    currentStatus = 'Time to panic.';
  }
  console.log(currentStatus);
}

react(true);
```

### Question 2 
In the code block below, Michael Jordan will be logged into the terminal.
```js
let bestPlayer = { name: "Lebron James" };
let theGOAT = bestPlayer;
bestPlayer.name = "Michael Jordan";
console.log(theGOAT.name);
```
 Since objects are reference types and assigning the `bestPlayer` object to `theGOAT` variable means that both variables will reference the same object. Changing `bestPlayer.name` to `"Michael Jordan"` results in  `theGoat.name` holding the same value.

### Question 3
```js
const theHustler = 'Laisha';

const shoutOut = () => {
  const theHustler = 'Paul';
  console.log(`${theHustler} is the hardest working person in the room.`);
}

shoutOut();
console.log(`${theHustler} is also the hardest working person in the room.`);
```
This code logs:
```
Paul is the hardest working person in the room.
Laisha is also the hardest working person in the room.
```

Since the `shoutOut` function is creating another variable called `theHustler` within its block scope, it doesnt affect the variable with the same name outside of the funnction.

### Question 4
What happens when we're declaring a **function** and we want it take as many **arguments** as the user wants to input? Normally a function can only take in the same amount of arguments as there are **parameters**, but there's a way to override that. Using **rest parameters**, your function can take in an *indefinite* amount of arguments and store them into an array.

Here's an example of this: 
```js
const sum = (...nums) => {
    let total = 0;
    for (let i = 0; i < nums.length; i++) {
        total += nums[i];
    }
    return total;
}
sum(1, 2, 10); // 13
sum(5); // 5
sum(100, 200, 800, 1, 1, 1); // 1103;

```
As you can see in the example, a rest function is used by placing three dots before the parameter `nums`. The function `sum` that was declared using a rest parameter takes numbers as arguments and returns the sum of them.

### Question 5
**Scope** determines whether **variables**, **functions**, or **expressions** can be referenced in different contexts. One way to think of scope would be to compare it to a house. Within a house you have different rooms, but there are certain things in the house that you can only access from a specific room. Even though the kitchen and the bedroom are in the same house, you can only cook in one of those rooms and sleep in the other.

Here's an example of scope:
```js
const tree = () => {
    const leavesColor = 'green';
    console.log(leaveColor);
}

tree(); // Logs green to the console
console.log(leaveColor); //Throws a reference error
```
In the example above, the `leavesColor` variable is declared within the tree function. When we try to then log `leavesColor` to the terminal outside of the function, we get a reference error since the variable was created in a different scope.


### Question 6
A module is a file that contains code which can be **imported** or **exported** to other files. Using different modules in your programs can help tame the clutter by separating different variables and functions that do specific things into other files.

```js
//File name: hobbies.js
const hobbies = ['piano', 'running', 'cooking', 'tv shows'];
module.exports = hobbies;
```
```js
//File name: index.js
const hobbies = require('./hobbies.js');
for (let i = 0; i < hobbies.length; i++) {
    console.log(`I like ${hobbies[i]}`);
}
```
Here we have two modules, **hobbies.js** and **index.js.** Within **hobbies.js** we created an array that holds different hobbies and exported it using `module.exports`. We then accessed the hobbies array within **index.js** by using the `require` function. Finally we were able to log all of the different elements in the array to the terminal.
### Question 7
```js
const removeLastPurely = (arr) => {
  const arr = [...arr];
  arrCopy.pop();
  return arrCopy;
}

const fruits = ['apple', 'banana', 'cherry', 'date'];
const fruitsMinusOne = removeLastFrom(fruits);
```

After this code runs, the `fruits` array will still be `[apple, banana, cherry, date]` and `fruitsMinusOne` will be `[apple, banana, cherry]`. It's necessary to make a copy of the array for this to be a pure function because pure functions don't mutate the input. Because arrays are reference types, the parameter holds the reference to the provided array, not a copy of the array's data. Therefore, mutating the input array would cause the side effect of mutating a value outside of the function's scope, making the function impure. We want the function to be pure so that the original array keeps its same values which can then be accessed again at a later point.
### Question 8
In order to represent each item in the shopping cart I would use an object. This allows me to give each item a price, an amount, and a name.
The entire shopping cart would be an array. Each item in the shopping cart will be the element of that array and it would simple to iterate through each of them.

```js
const shoppingCart = [
    {
     item: 'shirt',
     quantity: 3,
     price: 20,
    },
    {
     item: 'pants',
     quantity: 2,
     price: 25,
    },
    {
     item: 'bag of halloween candy',
     quantity: 1,
     price: 12,
    },
]
```
