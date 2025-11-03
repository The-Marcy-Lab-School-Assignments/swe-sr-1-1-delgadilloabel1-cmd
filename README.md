# swe-sr-1-1

Welcome to your first short response assignment! If the code that you write is what gets your foot in the door for a job interview, how you communicate is what will get you the job. So, treat these assignments seriously! Write your responses as if you were planning on publishing them in a blog for the world to see (and, if you're confident, actually publish them!).

## Setup

For guidance on setting up and submitting this assignment, refer to the Marcy lab School Docs How-To guide for [Working with Short Response and Coding Assignments](https://marcylabschool.gitbook.io/marcy-lab-school-docs/how-tos/working-with-assignments#how-to-work-on-assignments).

Here are some useful commands to remember.

```sh
npm i                   # install dependencies
git checkout -b draft   # switch to the draft branch before starting

git add -A              # add a changed file to the staging area
git commit -m 'message' # create a commit with the changes
git push                # push the new commit to the remote repo
```

## Prompt

Imagine you are teaching a brand new programmer a brief lesson about functions and function calls. Your lesson should have the following components:

* A technical definition ("According to MDN, a function is...").
* An explanation of the concept with an analogy ("You can think of a function a ...")
* An example of the syntax for an arrow function using a JavaScript code block (triple backticks)
* An explanation of the syntax using the terms **arrow function**, **parameter**, **code block**, **return statement**, and **call/invoke**.

Below, we've provided an outline for your response but feel free to modify it as you see fit.

### Response
## What is a Function?

According to MDN, functions are one of the fundamental building blocks in JavaScript. A function in JavaScript is similar to a procedure—a set of statements that performs a task or calculates a value. For a procedure to qualify as a function, it should take some input and return an output, where there’s a clear relationship between the two. To use a function, you must define it somewhere in the scope from which you wish to call it.

## Explaining with an Analogy

If you cook a lot like I do, this will make sense. Think of a function like preparing a meal; in this case, roasted chicken and potatoes.

Our *goal* (what we want to achieve) is dinner. Our *inputs* are the raw chicken and potatoes. The *steps* we take: seasoning, preheating, roasting, basting, and resting; are all the *procedures* inside the function. Finally, the *output* is the finished meal: a delicious roasted chicken and potatoes dinner.

So in coding terms, the function takes in the raw ingredients (input), processes them (the code block), and returns the cooked meal (output).



## Example of an Arrow Function

```javascript
const chickenAndPotatoes = (ingredients) => {
    const cookedMeal = "Roasted chicken and potatoes";
    return cookedMeal;
};
```


## Breaking Down the Syntax

Let’s walk through what’s happening here:

- **Arrow function**: This is a shorter way to write a function in JavaScript using the `=>` syntax.  
- **Parameter**: The word `ingredients` inside the parentheses is the input our function expects, like the raw chicken and potatoes.  
- **Code block**: Everything inside the curly braces `{ }` represents the steps or instructions the function follows, just like the steps you take while cooking.  
- **Return statement**: The line `return cookedMeal;` tells the function what result to send back once it’s done, in this case, the completed dinner.  
- **Call/invoke**: To actually use the function, we have to *call* it, like this:

```javascript
chickenAndPotatoes("raw chicken and potatoes");
```

That’s like pressing “start” on your oven, it runs all the steps and gives you the result.
