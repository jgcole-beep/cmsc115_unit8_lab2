# Reflection – AI Number Program Lab

##  Student Name:
Jelissa Coleman

##  GitHub Repository Link:
https://github.com/jgcole-beep/cmsc115_unit8_lab2.git

## Iteration 1

What the AI code does:
-The AI generated a `findResult` method that loops through the `values` array, adds all the integers together, and returns the total sum (returning `0` if the array is empty or null).

Tests passed/failed:
-Most basic array tests that expected a sum or single output did not line up with what the unit tests actually wanted for finding the largest number, so the max-value test cases failed.

What surprised you:
-Because the prompt only gave the method name and parameter list without saying what `findResult` was supposed to do, the AI just guessed a common behavior like summing the array. It showed me how vague prompts make AI guess requirements.

Commit message:
-Iteration 1: AI-generated implementation

---

## Iteration 2

What changed:
-Replaced the sum loop with a `for` loop that starts `max` at `values[0]` and updates `max` whenever it finds a larger element in the array, while throwing an `IllegalArgumentException` if the array is empty or null.

What improved:
-Normal arrays with positive, negative, or duplicate numbers now return the largest value instead of a sum, and starting at `values[0]` handles arrays where all numbers are below zero.

What still failed and why:
-The test case for an empty array still failed because throwing an exception did not match what the test expected for an empty input.

Commit message:
-Iteration 2: largest value implementation

---

## Iteration 3

Final behavior:
-`findResult(int[] values)` returns `Integer.MIN_VALUE` if the array is null or empty, and otherwise iterates through the array and returns the largest `int` value.

What was fixed:
-Changed the empty/null array branch to return `Integer.MIN_VALUE` instead of throwing an exception, which got all JUnit tests passing.

What you learned:
-Even small edge-case details like what a method should return on an empty array matter a lot in unit testing, and being specific in prompts saves time.

Commit message:
-Iteration 3: final version passing all test 

---

## Final Reflection

- How did AI responses change across prompts?
In Iteration 1, the AI had to guess what the method meant because the prompt only gave the signature. In Iteration 2, asking for the largest integer switched the logic to finding a maximum value. In Iteration 3, specifying what to return for an empty array fixed the exact edge case the tests checked. More specific prompts gave much more accurate code.
- How did testing affect your changes?
Running JUnit after each step showed right away when my code worked for normal cases but broke on edge cases. The failing empty-array test in Iteration 2 pointed directly to what needed to change in Iteration 3, and keeping `NumberProgramTest.java` unchanged gave a clear check that the final code worked properly.
- What did version control help you understand?
Using separate commits for each iteration made it easy to see how the program evolved step by step from a guess to a working solution. If a change had broken something unexpectedly, version control would let me check earlier versions and track what changed in each commit.p you understand?
