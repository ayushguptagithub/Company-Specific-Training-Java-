
# 🚀 PART 1: 100+ COMPANY CODING QUESTIONS (Structured Sheet)

👉 Divided topic-wise (so you can revise smartly)

---

## 🔹 1. BASICS (10 Questions)

1. Even or Odd
2. Prime Number
3. Factorial
4. Fibonacci Series
5. Swap without third variable
6. GCD & LCM
7. Armstrong Number
8. Palindrome Number
9. Sum of digits
10. Reverse number

---

## 🔹 2. PATTERNS (10 Questions)

1. Right triangle star
2. Pyramid
3. Inverted pyramid
4. Diamond pattern
5. Number triangle
6. Pascal triangle
7. Floyd’s triangle
8. Hollow square
9. Butterfly pattern
10. Zig-zag pattern

---

## 🔹 3. ARRAYS (20 Questions)

1. Find max/min
2. Second largest
3. Reverse array
4. Remove duplicates
5. Move zeros to end
6. Rotate array
7. Find missing number
8. Find duplicate
9. Two sum
10. Majority element
11. Intersection of arrays
12. Union of arrays
13. Prefix sum
14. Kadane’s algorithm
15. Stock buy/sell
16. Count inversions
17. Subarray sum = k
18. Longest subarray
19. Leaders in array
20. Rearrange positive/negative

---

## 🔹 4. STRINGS (20 Questions)

1. Reverse string
2. Palindrome string
3. Anagram
4. Count vowels/consonants
5. Remove duplicates
6. String compression
7. First non-repeating char
8. Longest substring without repeat
9. Longest palindrome substring
10. String rotation
11. Count words
12. Remove spaces
13. Check substring
14. Character frequency
15. Toggle case
16. Replace characters
17. Remove special chars
18. Check valid parentheses
19. Convert string to int
20. Compare strings

---

## 🔹 5. NUMBER + MATH (10 Questions)

1. Power of number
2. Square root
3. Perfect number
4. Strong number
5. Automorphic number
6. Harshad number
7. Binary to decimal
8. Decimal to binary
9. Count trailing zeros
10. Sum of series

---

## 🔹 6. LOGIC / MIXED (15 Questions)

1. Two sum
2. Three sum
3. Sliding window max
4. Longest consecutive sequence
5. Trapping rain water
6. Container with most water
7. Merge intervals
8. Find peak element
9. Kth largest element
10. Sort 0s,1s,2s
11. Subarray product
12. Rotate matrix
13. Spiral matrix
14. Search in rotated array
15. Find median

---

## 🔹 7. CORE CS MCQ (15 Questions)

👉 Asked in TCS/NQT/Infosys:

* OOP concepts
* DBMS normalization
* OS scheduling
* Networking basics
* Time complexity

---

# 🚀 PART 2: 10 MOST IMPORTANT QUESTIONS (WITH CODE)

---

## 🔥 1. Two Sum

```java
int arr[] = {2,7,11,15};
int target = 9;

for(int i=0;i<arr.length;i++){
    for(int j=i+1;j<arr.length;j++){
        if(arr[i]+arr[j]==target){
            System.out.println(i+" "+j);
        }
    }
}
```

---

## 🔥 2. Kadane’s Algorithm

```java
int max = arr[0], sum = 0;

for(int i=0;i<arr.length;i++){
    sum += arr[i];

    if(sum > max) max = sum;
    if(sum < 0) sum = 0;
}
```

---

## 🔥 3. Move Zeros

```java
int j = 0;

for(int i=0;i<arr.length;i++){
    if(arr[i] != 0){
        int temp = arr[i];
        arr[i] = arr[j];
        arr[j] = temp;
        j++;
    }
}
```

---

## 🔥 4. Anagram

```java
int count[] = new int[26];

for(int i=0;i<s1.length();i++){
    count[s1.charAt(i)-'a']++;
    count[s2.charAt(i)-'a']--;
}
```

---

## 🔥 5. Stock Buy Sell

```java
int min = arr[0], profit = 0;

for(int i=1;i<arr.length;i++){
    if(arr[i] < min) min = arr[i];
    else profit = Math.max(profit, arr[i]-min);
}
```

---

## 🔥 6. Reverse Array

```java
for(int i=0;i<arr.length/2;i++){
    int temp = arr[i];
    arr[i] = arr[arr.length-1-i];
    arr[arr.length-1-i] = temp;
}
```

---

## 🔥 7. Palindrome String

```java
String rev="";

for(int i=s.length()-1;i>=0;i--)
    rev+=s.charAt(i);
```

---

## 🔥 8. Frequency Count

```java
int freq[] = new int[10];

for(int i=0;i<arr.length;i++){
    freq[arr[i]]++;
}
```

---

## 🔥 9. Sliding Window

```java
int sum=0;

for(int i=0;i<k;i++)
    sum+=arr[i];

for(int i=k;i<arr.length;i++){
    sum+=arr[i]-arr[i-k];
}
```

---

## 🔥 10. Longest Substring

```java
String temp="";

for(int i=0;i<s.length();i++){
    temp="";
    for(int j=i;j<s.length();j++){
        if(temp.contains(""+s.charAt(j))) break;
        temp+=s.charAt(j);
    }
}
```

---

# 🚀 PART 3: MOCK TEST (TCS / INFOSYS LEVEL)

---

## 🧪 SECTION A: MCQs (Try yourself)

1. Time complexity of binary search?
2. Primary key can be NULL?
3. OS scheduling type?
4. HTTP stands for?
5. OOP pillar count?

---

## 🧪 SECTION B: CODING

---

### 🔥 Q1: Find Second Largest

```java
int max=Integer.MIN_VALUE, second=Integer.MIN_VALUE;

for(int i=0;i<arr.length;i++){
    if(arr[i]>max){
        second=max;
        max=arr[i];
    } else if(arr[i]>second && arr[i]!=max){
        second=arr[i];
    }
}
```

---

### 🔥 Q2: Remove Duplicates

```java
for(int i=0;i<arr.length;i++){
    boolean dup=false;

    for(int j=0;j<i;j++){
        if(arr[i]==arr[j]){
            dup=true;
            break;
        }
    }

    if(!dup) System.out.print(arr[i]+" ");
}
```

---

### 🔥 Q3: Check Anagram

```java
int count[] = new int[26];

for(int i=0;i<s1.length();i++){
    count[s1.charAt(i)-'a']++;
    count[s2.charAt(i)-'a']--;
}
```

---

### 🔥 Q4: Subarray Sum

```java
for(int i=0;i<n;i++){
    int sum=0;

    for(int j=i;j<n;j++){
        sum+=arr[j];

        if(sum==k)
            System.out.println(i+" "+j);
    }
}
```

---

### 🔥 Q5: Reverse Number

```java
int rev=0;

while(n>0){
    int d=n%10;
    rev=rev*10+d;
    n/=10;
}
```

---

# 🎯 FINAL STRATEGY (VERY IMPORTANT)

---

## 📅 7-Day Placement Plan

Day 1 → Basics + Patterns
Day 2 → Arrays
Day 3 → Strings
Day 4 → Mixed problems
Day 5 → Mock test
Day 6 → Weak topics
Day 7 → Final revision

---
