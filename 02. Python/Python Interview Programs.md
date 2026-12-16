
<h1 align="center">Top 20 Python Coding Interview Programs</h1>

## 1. Basic Python Programs

---

### Q1. Write a Python program to check whether a number is even or odd.

```python
num = 10

if num % 2 == 0:
    print("Even Number")
else:
    print("Odd Number")
```

---

### Q2. Write a Python program to check whether a number is prime.

```python
num = 7

if num > 1:
    for i in range(2, num):
        if num % i == 0:
            print("Not Prime")
            break
    else:
        print("Prime Number")
else:
    print("Not Prime")
```

---

### Q3. Write a Python program to find the factorial of a number.

```python
num = 5
fact = 1

for i in range(1, num + 1):
    fact = fact * i

print("Factorial:", fact)
```

---

### Q4. Write a Python program to print the Fibonacci series.

```python
n = 10
a = 0
b = 1

for i in range(n):
    print(a, end=" ")
    a, b = b, a + b
```

---

### Q5. Write a Python program to reverse a number.

```python
num = 12345
reverse = 0

while num > 0:
    digit = num % 10
    reverse = reverse * 10 + digit
    num = num // 10

print(reverse)
```

---

### Q6. Write a Python program to check whether a number is a palindrome.

```python
num = 121
temp = num
reverse = 0

while num > 0:
    digit = num % 10
    reverse = reverse * 10 + digit
    num = num // 10

if temp == reverse:
    print("Palindrome")
else:
    print("Not Palindrome")
```

---

### Q7. Write a Python program to check whether a number is an Armstrong number.

```python
num = 153
temp = num
total = 0

while num > 0:
    digit = num % 10
    total = total + digit  3
    num = num // 10

if temp == total:
    print("Armstrong Number")
else:
    print("Not Armstrong Number")
```

---

### Q8. Write a Python program to find the sum of digits of a number.

```python
num = 12345
total = 0

while num > 0:
    total += num % 10
    num //= 10

print("Sum:", total)
```

## 2. String Coding Programs

---

### Q9. Write a Python program to reverse a string.

```python
text = "Python"
print(text[::-1])
```

---

### Q10. Write a Python program to check whether a string is a palindrome.

```python
text = "madam"

if text == text[::-1]:
    print("Palindrome")
else:
    print("Not Palindrome")
```

---

### Q11. Write a Python program to count vowels and consonants.

```python
text = "Python Programming"
vowels = 0
consonants = 0

for ch in text.lower():
    if ch.isalpha():
        if ch in "aeiou":
            vowels += 1
        else:
            consonants += 1

print("Vowels:", vowels)
print("Consonants:", consonants)
```

---

### Q12. Write a Python program to count the frequency of each character.

```python
text = "programming"
frequency = {}

for ch in text:
    frequency[ch] = frequency.get(ch, 0) + 1

print(frequency)
```

---

### Q13. Write a Python program to remove duplicate characters from a string.

```python
text = "programming"
result = ""

for ch in text:
    if ch not in result:
        result += ch

print(result)
```

---

### Q14. Write a Python program to find the first non-repeating character.

```python
text = "swiss"

for ch in text:
    if text.count(ch) == 1:
        print(ch)
        break
```

## 3. List and Dictionary Programs

---

### Q15. Write a Python program to find the largest and smallest number in a list.

```python
numbers = [10, 25, 5, 40, 15]

print("Largest:", max(numbers))
print("Smallest:", min(numbers))
```

---

### Q16. Write a Python program to find the second-largest number in a list.

```python
numbers = [10, 20, 30, 40, 50]
unique_numbers = list(set(numbers))
unique_numbers.sort()

print("Second Largest:", unique_numbers[-2])
```

---

### Q17. Write a Python program to remove duplicates from a list.

```python
numbers = [1, 2, 3, 2, 4, 1, 5]
result = list(dict.fromkeys(numbers))

print(result)
```

---

### Q18. Write a Python program to find common elements between two lists.

```python
list1 = [1, 2, 3, 4, 5]
list2 = [3, 4, 5, 6, 7]
result = list(set(list1) & set(list2))

print(result)
```

## 4. Pattern Programming

---

### Q19. Write a Python program to print a right-angle triangle pattern.

```python
n = 5

for i in range(1, n + 1):
    print("* " * i)
```

Output:

```text
*
* *
* * *
* * * *
* * * * *
```

---

### Q20. Write a Python program to print a pyramid pattern.

```python
n = 5

for i in range(1, n + 1):
    print(" " * (n - i) + "* " * i)
```

Output:

```text
    *
   * *
  * * *
 * * * *
* * * * *
```

## Bonus: Important Python Programs to Practise Next

These are also useful for coding rounds:

21. Simple Calculator using `if-else`
22. Calculator using `match-case`
23. Check whether a year is a leap year.
24. Find the largest of three numbers.
25. Swap two numbers without a third variable.
26. Check whether two strings are anagrams.
27. Find missing numbers in a list.
28. Find duplicate elements in a list.
29. Print a diamond star pattern.
30. Generate multiplication tables.

## Interview Preparation Tips

- Practise writing code without copying.
- Understand the logic behind every program.
- Try solving problems using loops and functions.
- Practise edge cases such as empty lists, negative numbers and duplicate values.
- Explain the time complexity of your solution.

My recommendation: First master these 20 programs, then move to intermediate coding questions such as Two Sum, Anagrams, Missing Numbers, FizzBuzz, and Dictionary Frequency Count.