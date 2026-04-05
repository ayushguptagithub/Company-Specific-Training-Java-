---
# 🚀 DAY 1: CORE PROGRAMMING + PROBLEM SOLVING
---
# 🔹 1. PROGRAMMING BASICS (VERY IMPORTANT)

---

## 📌 1.1 Data Types

### 🧠 Explanation

Data types define  **what type of data a variable can store** .

### Types:

| Type    | Example | Use              |
| ------- | ------- | ---------------- |
| int     | 10      | numbers          |
| double  | 10.5    | decimals         |
| char    | 'A'     | single character |
| boolean | true    | conditions       |
| String  | "Ayush" | text             |

---

### 🌍 Real World Use

* Banking system → balance (double)
* Login → username (String)
* Voting → eligible (boolean)

---

### 💻 Example

```java
int age = 21;
double salary = 50000.50;
char grade = 'A';
boolean isPassed = true;
String name = "Ayush";
```

---

## 🔥 Problems (5)

### 1. Print all data types

```java
public class Main {
    public static void main(String[] args) {
        int a = 10;
        double b = 20.5;
        char c = 'X';
        boolean d = true;
        String e = "Hello";

        System.out.println(a+" "+b+" "+c+" "+d+" "+e);
    }
}
```

---

### 2. Add two numbers

```java
int a = 10, b = 20;
System.out.println(a + b);
```

---

### 3. Area of circle

```java
double r = 5;
double area = 3.14 * r * r;
System.out.println(area);
```

---

### 4. Swap two numbers

```java
int a = 5, b = 10;
int temp = a;
a = b;
b = temp;
```

---

### 5. Convert int to double

```java
int a = 10;
double b = a;
System.out.println(b);
```

---

# 🔹 1.2 Operators

---

## 🧠 Explanation

Operators perform operations on variables.

### Types:

* Arithmetic → + - * / %
* Relational → > < == !=
* Logical → && ||

---

## 🌍 Real Use

* Calculator → arithmetic
* Login validation → logical
* Comparison → relational

---

## 💻 Example

```java
int a = 10, b = 5;

System.out.println(a + b);
System.out.println(a > b);
System.out.println(a > 5 && b < 10);
```

---

## 🔥 Problems (5)

### 1. Even/Odd

```java
int n = 10;
if(n % 2 == 0)
    System.out.println("Even");
else
    System.out.println("Odd");
```

---

### 2. Largest of 2 numbers

```java
int a = 10, b = 20;
System.out.println(a > b ? a : b);
```

---

### 3. Check divisible by 5 & 3

```java
int n = 15;
if(n % 5 == 0 && n % 3 == 0)
    System.out.println("Yes");
```

---

### 4. Increment example

```java
int a = 5;
System.out.println(++a);
```

---

### 5. Compound operator

```java
int a = 10;
a += 5;
System.out.println(a);
```

---

# 🔹 1.3 Input / Output

---

## 🧠 Explanation

Used to take user input and display output.

---

## 🌍 Real Use

* Forms
* ATM input
* User interaction

---

## 💻 Example

```java
import java.util.Scanner;

Scanner sc = new Scanner(System.in);
int n = sc.nextInt();
System.out.println(n);
```

---

## 🔥 Problems (5)

### 1. Take name input

```java
String name = sc.next();
System.out.println(name);
```

---

### 2. Add two inputs

```java
int a = sc.nextInt();
int b = sc.nextInt();
System.out.println(a + b);
```

---

### 3. Take double input

```java
double d = sc.nextDouble();
```

---

### 4. Take character input

```java
char c = sc.next().charAt(0);
```

---

### 5. Print formatted output

```java
System.out.printf("Value = %d", 10);
```

---

# 🔹 1.4 Conditionals (if-else)

---

## 🧠 Explanation

Used for decision making.

---

## 🌍 Real Use

* Login systems
* ATM withdrawal
* Result system

---

## 💻 Example

```java
int age = 20;

if(age >= 18)
    System.out.println("Adult");
else
    System.out.println("Minor");
```

---

## 🔥 Problems (5)

### 1. Grade system

```java
int marks = 85;

if(marks >= 90) System.out.println("A");
else if(marks >= 75) System.out.println("B");
else System.out.println("C");
```

---

### 2. Leap year

```java
int year = 2024;

if(year % 4 == 0)
    System.out.println("Leap Year");
```

---

### 3. Positive/Negative

```java
int n = -5;

if(n > 0) System.out.println("Positive");
else System.out.println("Negative");
```

---

### 4. Largest of 3

```java
int a=10,b=20,c=30;

if(a>b && a>c) System.out.println(a);
else if(b>c) System.out.println(b);
else System.out.println(c);
```

---

### 5. Vowel check

```java
char ch = 'a';

if(ch=='a'||ch=='e'||ch=='i'||ch=='o'||ch=='u')
    System.out.println("Vowel");
```

---

# 🔹 2. LOOPS & LOGIC BUILDING

---

## 🧠 Explanation

Loops repeat tasks automatically.

---

## 🌍 Real Use

* Processing 1 million records
* Games
* Automation

---

## 💻 Types

### for loop

```java
for(int i=1;i<=5;i++){
    System.out.println(i);
}
```

---

### while loop

```java
int i=1;
while(i<=5){
    System.out.println(i);
    i++;
}
```

---

## 🔥 Problems (5)

---

### 1. Print 1–100

```java
for(int i=1;i<=100;i++)
    System.out.println(i);
```

---

### 2. Sum of numbers

```java
int sum=0;
for(int i=1;i<=5;i++)
    sum+=i;
```

---

### 3. Reverse number

```java
int n=123, rev=0;

while(n>0){
    int d=n%10;
    rev=rev*10+d;
    n/=10;
}
```

---

### 4. Multiplication table

```java
int n=5;
for(int i=1;i<=10;i++)
    System.out.println(n*i);
```

---

### 5. Pattern

```java
for(int i=1;i<=3;i++){
    for(int j=1;j<=i;j++)
        System.out.print("*");
    System.out.println();
}
```

---

# 🔹 3. NUMBER-BASED CODING

---

## 🧠 Explanation

Use `%` and `/` to break numbers.

---

## 🌍 Real Use

* OTP systems
* Password checks
* Encryption

---

## 🔥 Problems (5)

---

### 1. Palindrome

```java
int n=121, rev=0, temp=n;

while(n>0){
    int d=n%10;
    rev=rev*10+d;
    n/=10;
}

if(temp==rev) System.out.println("Palindrome");
```

---

### 2. Armstrong

```java
int n=153, sum=0, temp=n;

while(n>0){
    int d=n%10;
    sum+=d*d*d;
    n/=10;
}

if(sum==temp) System.out.println("Armstrong");
```

---

### 3. Factorial

```java
int n=5, fact=1;

for(int i=1;i<=n;i++)
    fact*=i;
```

---

### 4. Count digits

```java
int n=1234, count=0;

while(n>0){
    count++;
    n/=10;
}
```

---

### 5. Prime number

```java
int n=7, flag=0;

for(int i=2;i<n;i++){
    if(n%i==0){
        flag=1;
        break;
    }
}

if(flag==0) System.out.println("Prime");
```

---

# 🔹 4. ARRAYS (VERY IMPORTANT)

---

## 🧠 Explanation

Array stores multiple values in one variable.

---

## 🌍 Real Use

* Marks list
* Sensor data
* Search engine

---

## 💻 Example

```java
int arr[] = {1,2,3,4};
```

---

## 🔥 Problems (5)

---

### 1. Traversal

```java
for(int i=0;i<arr.length;i++)
    System.out.println(arr[i]);
```

---

### 2. Max element

```java
int max=arr[0];

for(int i=1;i<arr.length;i++){
    if(arr[i]>max)
        max=arr[i];
}
```

---

### 3. Linear search

```java
int key=3;

for(int i=0;i<arr.length;i++){
    if(arr[i]==key)
        System.out.println("Found");
}
```

---

### 4. Reverse array

```java
for(int i=arr.length-1;i>=0;i--)
    System.out.print(arr[i]);
```

---

### 5. Sum of array

```java
int sum=0;

for(int i=0;i<arr.length;i++)
    sum+=arr[i];
```

---

# 🔹 5. STRINGS (VERY HIGH WEIGHTAGE)

---

## 🧠 Explanation

String = sequence of characters (immutable)

---

## 🌍 Real Use

* Chat apps
* Search engines
* Password validation

---

## 💻 Example

```java
String s = "Ayush";
```

---

## 🔥 Problems (5)

---

### 1. Reverse string

```java
String s="hello";

for(int i=s.length()-1;i>=0;i--)
    System.out.print(s.charAt(i));
```

---

### 2. Count vowels

```java
String s="hello";
int count=0;

for(int i=0;i<s.length();i++){
    char c=s.charAt(i);
    if(c=='a'||c=='e'||c=='i'||c=='o'||c=='u')
        count++;
}
```

---

### 3. Palindrome string

```java
String s="madam";
String rev="";

for(int i=s.length()-1;i>=0;i--)
    rev+=s.charAt(i);

if(s.equals(rev)) System.out.println("Palindrome");
```

---

### 4. Remove spaces

```java
String s="hello world";
s=s.replace(" ","");
```

---

### 5. Count words

```java
String s="I am Ayush";
String arr[]=s.split(" ");
System.out.println(arr.length);
```

---
