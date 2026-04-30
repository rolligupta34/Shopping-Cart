# 🛒 Smart Shopping Cart Optimizer

A console-based JavaScript project that helps users choose the best products within a fixed budget using **Greedy Algorithm** and **Dynamic Programming (0/1 Knapsack)**. It compares both methods and selects the most efficient shopping combination.

---

## 📌 Overview

Shopping within a limited budget can be difficult when there are many product choices. This project solves that problem by selecting products that give maximum value and satisfaction.

The system takes product details, accepts a budget, applies optimization techniques, and compares results from Greedy and Dynamic Programming approaches.

---

## 🚀 Features

- Console-based interactive project  
- Add multiple products with price and satisfaction score  
- Remove unwanted items  
- Add products dynamically  
- Set custom budget  
- Multiple shopping priority modes  
- Greedy Algorithm implementation  
- Dynamic Programming (Knapsack) implementation  
- Compare both algorithm results  
- Auto-generate final bill in text file  

---

## 🧠 Algorithms Used

### Greedy Algorithm

Selects products step-by-step based on chosen priority mode.

**Modes:**
- Lowest Cost First  
- Highest Satisfaction First  
- Best Value (Satisfaction / Price Ratio)  

**Advantages:**
- Fast execution  
- Simple logic  
- Useful for quick decisions  

**Limitation:**  
May not always give the optimal result.

---

### Dynamic Programming (0/1 Knapsack)

Checks all possible valid combinations and selects the set of products with maximum satisfaction under the given budget.

**Advantages:**
- Provides optimal solution  
- Best for budget optimization  

**Limitation:**
- Slower for larger inputs  
- Uses more memory  

---

## 🛠️ Technologies Used

- JavaScript  
- Node.js  
- Readline Module  
- File System Module (`fs`)  

---

## 📂 Project Structure

```bash
shopping_Cart/
│── shopping_Cart.js
│── bill.txt
│── README.md<img width="2880" height="1620" alt="image" src="https://github.com/user-attachments/assets/807aae45-4e13-4f3d-982a-f2db9c85331f" />
