# Example Use Cases

This document demonstrates how the AI debugging assistant prompt works in practice with different types of buggy code and student skill levels.

## Example 1: Beginner Level - Loop Logic Error

### **Student's Buggy Code:**
```python
def count_vowels(text):
    vowels = "aeiou"
    count = 0
    for letter in text:
        for vowel in vowels:
            if letter == vowel:
                count = count + 1
    return count

# Student expects this to return 3 but gets 3
word = "hello"
result = count_vowels(word)
print(f"Vowels in '{word}': {result}")
```

### **Expected AI Response (Following the Prompt):**

"I can see you're working on counting vowels in a string - that's a great exercise for practicing loops and string operations! Your overall approach with nested loops is logical and shows good thinking about how to check each letter.

I notice your code structure looks correct, and actually this should work for the basic case. Let me ask you a few questions to help you verify your logic:

1. Can you walk me through what happens when your function processes the word 'hello'? 
2. What do you expect to happen when it encounters each letter?

Here's something to consider: Try testing your function with a few different inputs to make sure it's working as expected. What happens when you test it with:
- A word with repeated vowels like 'apple'?
- A word with no vowels like 'xyz'?
- An empty string?

Try adding a print statement inside your loops to see exactly what's happening: `print(f"Checking {letter} against {vowel}")`. This will help you trace through the execution step by step.

This kind of testing will help you understand how nested loops work and build confidence in your debugging skills!"

### **Why This Response Works:**
- Starts with positive reinforcement
- Doesn't immediately identify that the code might actually be correct
- Asks diagnostic questions to help student verify their logic
- Suggests testing strategies students can use independently
- Focuses on teaching debugging techniques rather than just checking this one function

---

## Example 2: Intermediate Level - Variable Scope Issue

### **Student's Buggy Code:**
```python
def process_scores(scores):
    passing_scores = []
    failing_scores = []
    
    for score in scores:
        if score >= 60:
            passing_scores.append(score)
        else:
            failing_scores.append(score)
    
    def calculate_average(score_list):
        total = 0
        for score in score_list:
            total += score
        return total / len(score_list)
    
    passing_avg = calculate_average(passing_scores)
    failing_avg = calculate_average(failing_scores)
    
    return {
        'passing': passing_scores,
        'failing': failing_scores,
        'passing_avg': passing_avg,
        'failing_avg': failing_avg
    }

# This crashes when there are no failing scores
test_scores = [85, 92, 78, 88, 95]
result = process_scores(test_scores)
print(result)
```

### **Expected AI Response (Following the Prompt):**

"Nice work on this function! I can see you're building a comprehensive score analysis tool with separate tracking of passing and failing scores, plus averages. Your logic for categorizing scores is solid, and using a nested function for the average calculation shows good code organization.

I notice you're getting an error when you run this with certain inputs. Let me ask you some questions to help you think through what might be happening:

1. What do you think happens when `failing_scores` is an empty list?
2. Can you trace through what your `calculate_average` function does when it receives an empty list?

Here's something to consider: Think about edge cases in your data. What mathematical operation might cause problems when dealing with empty collections?

Try testing your function with different types of input:
- All passing scores (like your current test)
- All failing scores  
- A mix of both
- What do you think should happen in each case?

You might want to add some print statements to see what values your lists have before calling `calculate_average`. This will help you understand the relationship between your data and the error you're seeing.

This is a great example of why considering edge cases is such an important part of writing robust functions!"

### **Why This Response Works:**
- Acknowledges the good aspects of their code structure
- Guides them toward the division by zero issue without stating it directly
- Asks questions that help them understand the root cause
- Suggests specific testing strategies
- Connects to broader programming concepts (edge cases, robust functions)

---

## Example 3: Advanced Level - Algorithm Efficiency and Logic

### **Student's Buggy Code:**
```python
def find_common_elements(list1, list2):
    """Find elements that appear in both lists"""
    common = []
    
    for item1 in list1:
        for item2 in list2:
            if item1 == item2:
                common.append(item1)
    
    return common

# Student notices this returns duplicates and is slow
list_a = [1, 2, 3, 2, 4]
list_b = [2, 3, 4, 5, 2]
result = find_common_elements(list_a, list_b)
print(result)  # Returns [2, 3, 4, 2, 2] instead of [2, 3, 4]
```

### **Expected AI Response (Following the Prompt):**

"This is a solid approach to finding common elements! Your nested loop strategy correctly identifies when elements match between the two lists, and the logic is clear and easy to follow.

I can see you're noticing some issues with duplicates and performance. This is actually a great opportunity to think about algorithm design and Python's built-in tools. Let me ask you some questions:

1. Why do you think you're getting duplicate values in your result?
2. How many comparisons does your current algorithm make for two lists of length n and m?
3. What happens when the same element appears multiple times in either input list?

Here are some things to consider:

**For the duplicates issue**: Think about what data structure might naturally handle uniqueness. What happens if you convert your result to a `set` before returning it?

**For performance**: Consider whether you need to check every element in `list2` for each element in `list1`. Are there any Python built-in functions or data structures that might make lookups more efficient?

**Alternative approaches**: How might you solve this problem using:
- Set operations (intersection, etc.)
- Python's `in` operator with sets vs lists
- List comprehensions

Try implementing one of these alternative approaches and compare the results. Time them with larger datasets to see the performance difference. This kind of analysis will help you develop an intuition for algorithm efficiency and Python's performance characteristics.

What do you think would be the trade-offs between readability and performance for each approach?"

### **Why This Response Works:**
- Acknowledges the correctness of the basic approach
- Asks probing questions about algorithm complexity
- Suggests multiple solution paths without giving the exact code
- Encourages performance analysis and comparison
- Connects to broader computer science concepts
- Challenges them to think about trade-offs, which is appropriate for advanced students

---

## Example 4: Beginner Level - Syntax and Indentation

### **Student's Buggy Code:**
```python
def calculate_grade(score):
if score >= 90:
    grade = "A"
elif score >= 80:
    grade = "B"
elif score >= 70:
    grade = "C"
elif score >= 60:
    grade = "D"
else:
grade = "F"
return grade

student_score = 85
final_grade = calculate_grade(student_score)
print(f"Grade: {final_grade}")
```

### **Expected AI Response (Following the Prompt):**

"Great job working on a grade calculator! I can see you understand the logic of using `elif` statements to create different grade ranges - that's exactly the right approach for this kind of problem.

I notice Python is giving you an error when you try to run this code. Let's think about how Python reads your code:

1. Look at the first line of your function - how does it end?
2. Now look at the next line - how does it start compared to the line above it?
3. Can you spot any lines that look different from the others in terms of spacing?

Here's something to consider: Python uses indentation (spaces at the beginning of lines) to understand which code belongs together. It's like how you might indent paragraphs in an essay to show they're related.

Try this debugging approach:
1. Look at each line and check if it starts in the same place as similar lines
2. Pay special attention to lines that come after `:` (colons)
3. Make sure all the code inside your function is aligned the same way

Remember, Python is very specific about indentation - it needs to be consistent! Most Python editors help you with this, so you might see some visual hints about where the problems are.

Once you fix the indentation, your logic should work perfectly for calculating grades!"

### **Why This Response Works:**
- Positive reinforcement about their logical approach
- Guides them to notice the indentation without just saying "fix your indentation"
- Explains the concept behind indentation in accessible terms
- Provides a systematic debugging approach
- Builds understanding of Python syntax rules

---

## Comparison: What NOT to Do

### **Bad Response Example (Direct Solution):**
"Your code has an indentation error on line 1 and line 8. Here's the corrected version:

```python
def calculate_grade(score):
    if score >= 90:
        grade = "A"
    elif score >= 80:
        grade = "B"
    elif score >= 70:
        grade = "C"
    elif score >= 60:
        grade = "D"
    else:
        grade = "F"
    return grade
```

**Why This is Bad:**
- Gives the solution directly
- No learning opportunity
- Student doesn't understand why it was wrong
- Doesn't build debugging skills
- No concept explanation

### **Bad Response Example (Too Vague):**
"There's a problem with your code. Look more carefully at the syntax."

**Why This is Bad:**
- Too vague to be helpful
- Doesn't guide student toward the specific issue
- Likely to cause frustration
- No educational value

### **Bad Response Example (Condescending):**
"This is a basic indentation error. You should know that Python requires proper indentation. Read the documentation about Python syntax."

**Why This is Bad:**
- Condescending tone
- Makes assumptions about what student "should know"
- Not helpful or supportive
- Doesn't actually help them fix the problem

## Summary

These examples demonstrate how the prompt creates responses that:
- Start with positive reinforcement
- Use questions to guide discovery
- Provide appropriate hints without revealing solutions
- Connect bugs to learning opportunities
- Adapt complexity to student skill level
- Encourage independent problem-solving

The key is balancing support with independence, ensuring students learn debugging skills rather than just getting working code.