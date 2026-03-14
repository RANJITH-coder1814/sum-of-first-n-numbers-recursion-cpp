# sum-of-first-n-numbers-recursion-cpp
A simple C++ program to calculate the sum of the first N natural numbers using recursion. This project demonstrates how recursive functions work by repeatedly calling the function until the base condition is reached.
# Sum of First N Numbers using Recursion (C++)

## 📌 Overview

This project demonstrates how to calculate the **sum of the first N natural numbers using recursion** in C++.

Recursion is a programming technique where a function **calls itself repeatedly** until a **base case** stops the process.

## 🚀 Features

* Simple recursive implementation
* Beginner-friendly code
* Demonstrates base case and recursive calls

## 🧠 Algorithm

1. Take input number **N**.
2. If **N equals 0**, return **0** (base case).
3. Otherwise return **N + sum(N - 1)**.
4. The recursion continues until **N becomes 0**.

## 💻 Code

```cpp
#include <iostream>
using namespace std;

int sumN(int n) {
    if (n == 0)
        return 0;

    return n + sumN(n - 1);
}

int main() {
    int n;
    cin >> n;

    cout << sumN(n);

    return 0;
}
```

## ▶️ Example

Input

```
5
```

Output

```
15
```

Explanation
5 + 4 + 3 + 2 + 1 = **15**

## ⏱️ Time Complexity

**O(N)**

## 📚 Concepts Used

* Recursion
* Base Case
* Function Calls

## 📂 Project Structure

```
sum-of-first-n-numbers-recursion-cpp
│
├── main.cpp
└── README.md
```
