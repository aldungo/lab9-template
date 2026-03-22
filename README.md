# Lab 9: Monte Carlo Simulation - Die Rolls
**Due Date:** @ 11:59 the night *before* next lab

**Submission:** Push to GitHub repository + Submit link to Blackboard

---

## 📋 Overview
This lab introduces **Monte Carlo simulations**—a powerful computational technique that uses repeated random sampling to understand probabilistic events. You'll simulate thousands of die rolls to observe how experimental probabilities converge to theoretical expectations. This fundamental approach is used across finance, physics, engineering, and artificial intelligence to model uncertainty and make predictions.

**Learning Objectives:**
- Use `for` loops to execute repeated iterations
- Generate random numbers within a specified range
- Use conditional logic to categorize random outcomes
- Accumulate and track frequency data over many trials
- Calculate and display percentages with proper formatting
- Avoid integer division errors in percentage calculations
- Understand how experimental probability approaches theoretical probability
- Apply simulation techniques to real-world probabilistic problems

---

## 🚀 Getting Started with GitHub Codespaces

### Initial Setup
1. **Accept the assignment** via the GitHub Classroom link provided
2. **Open your repository** in GitHub Codespaces:
   - Click the green "**Code**" button
   - Select "**Codespaces**" tab
   - Click "**Create codespace on main**"
3. **Wait for the environment to load** (this may take 1-2 minutes on first launch)
4. **Explore your workspace** - On the left side, you'll see the file explorer with:
   - `README.md` (this file)
   - `InClass9_FirstName_LastName.java` - for your in-class activity
   - Other supporting files

**Note:** You will create the `Lab9_FirstName_LastName.java` file yourself. Update all filenames and class headers with your actual first and last name.

---

## 📚 Key Concepts for This Lab

This lab builds on fundamental concepts you've learned in class. You'll need to apply your knowledge of loops, random number generation, and conditional statements. **Review your lecture notes, textbook, and class examples** for detailed explanations and syntax.

### What is a Monte Carlo Simulation?
A **Monte Carlo simulation** involves repeatedly performing an action and analyzing the outcomes to understand patterns or probabilities. Named after the famous Monte Carlo casino in Monaco, this technique is used to:
- Verify mathematical models
- Calculate probabilities of complex events
- Make predictions under uncertainty
- Test theories through computational experimentation

### For Loops
A **for loop** is ideal when you know exactly how many iterations you need. In this lab, you'll run exactly 10,000 trials.

**Key Pattern for this lab:**
```java
for (int i = 0; i < numberOfTrials; i++) {
    // Generate random outcome
    // Update counters based on outcome
}
```

Review your textbook's section on `for` loops for complete syntax and examples.

### Random Number Generation
Java provides multiple ways to generate random numbers. To simulate a six-sided die:
- Generate numbers from 1 to 6 (inclusive)
- Research `Math.random()` or the `Random` class and how to generate numbers in a specific range
- Remember: Computer random numbers are "pseudo-random" but sufficient for simulations

**Hint:** Look up how to generate random integers within a specific range in your textbook or class notes.

### Conditional Logic for Categorization
You'll need to categorize each random outcome and increment the appropriate counter. Consider:
- How do you check which number was rolled?
- What control structure allows you to handle multiple mutually exclusive cases?
- Review `if-else-if` chains or `switch` statements in your textbook

### Percentage Calculations
To calculate what percentage each outcome represents:
- Formula: (count / total) × 100
- **Integer Division Warning:** When dividing integers in Java, the result is truncated
- Research how to force floating-point division when needed

### Formatting Output
The `printf()` method allows you to control decimal precision. You'll need to format percentages to exactly two decimal places.

**Research:** Look up the format specifier for floating-point numbers. Your textbook has examples of `printf()` formatting.

---

**Before starting the lab, make sure you understand:**
- How to structure a `for` loop with a specific number of iterations
- How to generate random numbers within a range
- How to use conditional logic to categorize outcomes
- How to avoid integer division when calculating percentages
- How to format output with `printf()` to two decimal places

**Refer to:** Your lecture notes, textbook chapters on loops and random number generation, and in-class examples.

---

## 📝 Part 1: In-Class Activity (Participation Points)
**File to Work With:** `InClass9_FirstName_LastName.java`

### Background
Consider this probability puzzle: **Two coins are flipped and one of the results is determined to be heads. What is the probability that the other coin is also heads?**

This is a classic conditional probability problem! The intuitive answer might seem like 50%, but the actual answer is different. You'll use a Monte Carlo simulation to discover the truth.

### Task
Write a program that simulates flipping two coins 10,000 times and calculates conditional probabilities.

**Requirements:**
1. **Update** the filename and class name with your actual first and last name

2. **Declare and initialize variables** to store:
   - Variables to hold each coin flip result (0 = tails, 1 = heads)
   - A counter for trials where at least one result is heads
   - A counter for trials where both results are heads
   - A counter for trials where exactly one result is heads
   
   **Think about:** What type should these variables be? What values should counters start at? Choose descriptive variable names.

3. **Write a for loop** that runs 10,000 times:
   - Generate two random numbers (0 or 1) representing coin flips
   - Use conditional logic to determine the outcome and update your counters
   - Think about: How do you check if at least one is heads? Both are heads? Exactly one is heads?

4. **Calculate and display** the results:
   - Total trials with at least one heads
   - Total trials with both heads
   - Total trials with exactly one heads
   - **Conditional probability:** If at least one coin is heads, what's the probability both are heads?
   - **Conditional probability:** If at least one coin is heads, what's the probability exactly one is heads?
   - Format percentages to two decimal places using `printf()`

### Example Output
```
There were 7489 trials with at least one result being heads.
There were 2511 trials with both results being heads.
There were 4978 trials with only one result being heads.
If at least one coin flip is heads, the probability that both are heads is 33.52%.
If at least one coin flip is heads, the probability that only one is heads is 66.48%.
```

**Note:** Your exact numbers will vary due to randomness, but the percentages should be close to 33.33% and 66.67%.

💡 **Remember:** Take a screenshot of your terminal output showing your program results and add it to your repository (drag and drop into the file explorer on the left).

### Think About It
Why isn't the answer 50% for both coins being heads? When you know at least one is heads, there are three equally likely scenarios:
1. First is heads, second is tails
2. First is tails, second is heads
3. Both are heads

Only one of these three scenarios has both coins as heads, giving us approximately 33.33%!

---

## 🔬 Part 2: Main Lab Assignment

### Background
You're creating a Monte Carlo simulation to verify the fairness of a six-sided die. In a perfect world, each face should appear exactly 16.67% of the time (1/6 ≈ 16.67%). By simulating 10,000 rolls, you can observe how experimental results converge toward theoretical probability.

### Task
Create a file named `Lab9_FirstName_LastName.java` (replace with your actual name). Remember to include comprehensive comments summarizing the program's purpose and approach.

### Requirements

1. **Set up your class**
   - Create your class with the name matching your filename
   - Include a detailed header comment with your name, date, and program purpose

2. **Declare and initialize variables**
   
   You will need **six integer variables** to track:
   - How many times each die face (1 through 6) appears
   
   **Think carefully:** What should counters start at? Why? Consider naming your variables descriptively.

3. **Implement the for loop**
   
   Create a `for` loop that runs exactly 10,000 times:
   - Generate a random number from 1 to 6 (simulating a die roll)
   - Use conditional logic (`if-else-if` or `switch`) to determine which number was rolled
   - Increment the appropriate counter based on the roll

4. **Calculate and display results**
   
   After the loop completes, display the results:
   - For each die face (1 through 6):
     - Display the total count for that face
     - Calculate and display the percentage that face appeared
   - Format all percentages to exactly two decimal places using `printf()`
   - **Watch out:** How do you prevent integer division when calculating percentages?

### Example Output
```
Die Roll Results (10,000 rolls):

The total amount of ones rolled is 1634. The probability of rolling a one is 16.34%.
The total amount of twos rolled is 1667. The probability of rolling a two is 16.67%.
The total amount of threes rolled is 1775. The probability of rolling a three is 17.75%.
The total amount of fours rolled is 1651. The probability of rolling a four is 16.51%.
The total amount of fives rolled is 1648. The probability of rolling a five is 16.48%.
The total amount of sixes rolled is 1625. The probability of rolling a six is 16.25%.
```

**Note:** Your exact numbers will vary each time you run the program due to randomness.

💡 **Remember:** Take a screenshot of your terminal output showing your program results and add it to your repository (drag and drop into the file explorer on the left). This program is a fun and different approach as it *DOES NOT* require input—run it as many times as you desire to see different results each time!

### Verification
All six percentages should:
- Be relatively close to 16.67% (the theoretical probability)
- Add up to approximately 100% (allowing for rounding)
- Vary slightly each time you run the program

---

## ⚠️ Common Mistakes to Avoid

1. **Incorrect random number range**
   - Make sure you're generating numbers from 1 to 6, not 0 to 5
   - Research the proper syntax for `nextInt()` with bounds

2. **Integer division in percentage calculations**
   - `count / 10000 * 100` will give you 0 for all results!
   - You need to force at least one operand to be a floating-point number
   - Research casting or using decimal literals (e.g., `100.0`)

3. **Not initializing counters**
   - All counter variables must start at 0
   - Uninitialized variables will cause compilation errors

4. **Wrong format specifier in printf()**
   - Different data types require different format specifiers
   - Review your notes on `printf()` format codes for floating-point numbers
   - Don't forget to specify the decimal precision (`.2f` for two decimal places)

5. **Incorrect random number generation**
   - Make sure you understand how to generate random numbers in the correct range
   - If using `Math.random()`, remember it returns a value from 0.0 (inclusive) to 1.0 (exclusive)

6. **Off-by-one errors in the loop**
   - Make sure your loop runs exactly 10,000 times
   - Double-check your loop condition

---

## 🧪 Testing Your Program

Test your programs thoroughly:

### Testing the In-Class Activity
Run your coin flip program multiple times:
- The "both heads" probability should consistently be around 33-34%
- The "exactly one heads" probability should consistently be around 66-67%
- The two probabilities should sum to approximately 100%

### Testing the Main Lab
Run your die roll program multiple times and verify:

**Test 1: Range Check**
- All counts should be positive numbers
- No count should be 0 (extremely unlikely with 10,000 rolls)
- All percentages should be between 0% and 100%

**Test 2: Sum Check**
- Add all six counts together - they should equal exactly 10,000
- Add all six percentages - they should sum to approximately 100% (may be slightly off due to rounding)

**Test 3: Fairness Check**
- Each percentage should be relatively close to 16.67%
- Deviations of ±2% are normal due to randomness
- If one number appears only 5% or 30% of the time, check your random number generation

**Test 4: Multiple Runs**
- Run the program 3-5 times
- Results should vary each time (if they're identical, your random number generator isn't working)
- Over multiple runs, all numbers should appear with roughly equal frequency

### 💡 Fun Experiment
Try changing the number of trials from 10,000 to:
- 100 trials - notice larger variation from 16.67%
- 1,000 trials - variation decreases
- 100,000 trials - percentages get very close to 16.67%

This demonstrates the **Law of Large Numbers**: as sample size increases, experimental results converge to theoretical probability!

---

## 💾 Submitting Your Lab

### Using VS Code in Codespaces

**Important:** Before submitting, make sure you have:
- Your completed `.java` file(s) with your actual first and last name
- A screenshot of your terminal output saved in the repository

**Stage your changes:**
1. Click the **Source Control** icon in the left sidebar (looks like a branching diagram)
2. You'll see your changed files under "Changes" (including your .java files and screenshot)
3. Click the **+** button next to each file to stage it (or click the + next to "Changes" to stage all)

**Commit your changes:**
1. Type a descriptive message in the text box at the top (e.g., "Completed Lab 9 - Monte Carlo Simulation")
2. Click the **✓ Commit** button (or press Ctrl+Enter)

**Push to GitHub (SYNC):**
1. Click the **•••** (three dots) menu in the Source Control panel
2. Select **Push** (or click the **Sync Changes** button)
3. Your changes are now on GitHub!

**Verify your submission:**
1. Go to your GitHub repository in a web browser
2. Verify that your files appear with the correct names
3. Check that your latest commit message is visible

**Submit to Blackboard:**
1. Copy the URL of your GitHub repository from the address bar
2. Go to the Lab 9 assignment on Blackboard
3. Submit the GitHub repository URL as confirmation that you are DONE

---

## 🎉 Congratulations!

**Excellent work!** You've completed Lab 9 and learned about Monte Carlo simulations—a powerful technique used across many fields. The skills you've developed in this lab extend far beyond die rolls:

- **Finance:** Modeling stock price movements and risk assessment
- **Physics:** Simulating particle interactions and quantum mechanics
- **Engineering:** Testing system reliability and failure modes
- **Artificial Intelligence:** Training reinforcement learning algorithms
- **Climate Science:** Projecting future climate scenarios

Remember to run your program multiple times and observe how the percentages vary slightly but generally hover around the expected 16.67%. This is the essence of Monte Carlo simulation: using randomness to reveal underlying patterns and probabilities.

**Important:** Focus on completing the lab assignment. Do NOT edit or tamper with any test files, markdown files, or class files if they appear in your repository.
