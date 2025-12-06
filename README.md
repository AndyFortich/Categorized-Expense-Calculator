# 💰 Categorized-Expense-Calculator

**Bachelor of Science in Information Technology**

---

## 👥 Team Members

| Name | Role |
|------|------|
| FORTICH, ANTHONY DANIELLE | Developer & Documentation |
| GAHOL, KIRK DENNIEL | Developer & Documentation |
| TENORIO, MARTIN EMMANUEL | Developer & Documentation |

---

## 📋 Overview

The project is a console-based Java application that implements full CRUD (Create, Read, Update, Delete) operations to help users manage their daily expenses in Philippine Pesos (₱). The program greets the user by name and provides an interactive menu system for complete expense management.

The application uses the `SimpleCalculatorManager` class to handle all expense operations, storing records in an `ArrayList` of `ExpenseRecord` objects. Each record contains an amount and category, allowing users to track, modify, and analyze their spending patterns efficiently.

This application demonstrates core Object-Oriented Programming (OOP) principles and complete CRUD functionality.

---

## ✨ Features & Capabilities

| Feature | Description | Status |
|---------|-------------|--------|
| **CREATE** | Add new expense records with custom categories and amounts | Implemented |
| **READ** | View all recorded expenses with index numbers and total spending | Implemented |
| **UPDATE** | Modify existing expense records (category and amount) | Implemented |
| **DELETE** | Remove specific expense records by index | Implemented |

### 🎮 CRUD Operations Explained

**CREATE** - Add new expenses with any category name and amount

**READ** - View all expenses with indexed list and running total

**UPDATE** - Edit existing expense category and amount

**DELETE** - Remove unwanted expense records

---

## 💾 Data Storage

- **Type:** In-Memory (ArrayList)
- **Structure:** List<ExpenseRecord>
- **Persistence:** Session-based

---

## 🚀 How To Run The Application

### Option 1: Run in Visual Studio Code

| Step | Action | Details |
|------|--------|---------|
| 1 | Install VS Code | Download from [code.visualstudio.com](https://code.visualstudio.com/) |
| 2 | Install Java Extension | Install "Extension Pack for Java" from VS Code marketplace |
| 3 | Open Project | Open the folder containing your `.java` files |
| 4 | Run | Click the "Run" button or press `F5` to execute |

### Option 2: Run in JDoodle (Recommend)

| Step | Action | Details |
|------|--------|---------|
| 1 | Visit JDoodle | Go to [jdoodle.com/online-java-compiler](https://www.jdoodle.com/online-java-compiler) |
| 2 | Copy Code | Copy your Java source code |
| 3 | Paste Code | Paste into the JDoodle editor |
| 4 | Execute | Click the "Execute" button to run |

---

## 🎯 Object-Oriented Programming Principles

### 1. __Encapsulation__ 🔒

**Definition:** Bundling data and the methods that operate on that data into a single unit (the class), and restricting direct access to the data.

**Application:** The `SimpleCalculatorManager` class encapsulates the essential expense data (`expenseHistory`). These fields are kept private, meaning they cannot be accessed or changed directly from the main method. You are forced to use the public CRUD methods, which control the data's integrity.

### 2. __Abstraction__ 💡

**Definition:** Showing only the essential features of an object and hiding the complex internal details.

**Application:** The CRUD methods (`addAmount()`, `updateRecord()`, `deleteRecord()`) act as simple interfaces. They hide the complexity of managing the ArrayList internally. The user only needs to know what each method does, not how it manages the data structure.

### 3. __Polymorphism__ 🎭

**Definition:** The ability of an object to take many forms, often demonstrated by one method name having different implementations across different objects.

**Application:** The `toString()` method in the `ExpenseRecord` class is an example of method overriding. Every time the program displays an `ExpenseRecord` object, it executes its specific, customized version of `toString()` to output a clean, readable string (e.g., "Food: ₱ 150.00") instead of the default, unreadable Java output.

### 4. __Objects (Class Instances)__ 🎲

**Definition:** A runtime instance of a class that combines state (data) and behavior (methods).

**Application:**
- The `manager` object (`SimpleCalculatorManager` instance) is the central tool that holds all the current data and logic
- Every time the user enters a new expense, a new `ExpenseRecord` object is created to permanently store that transaction's unique amount and category

---

## 📸 Example Output

```
Welcome to the Expense Tracker!
Please enter your name : Cutie

=============================
EXPENSE TRACKER for Cutie
=============================
1. Create Expense
2. Read All Expenses
3. Update Expense
4. Delete Expense
0. Exit
Enter choice: 1
Enter category: Food
Enter amount: ₱ 150.75
  ✅ Added Food: ₱ 150.75

=============================
EXPENSE TRACKER for Cutie
=============================
1. Create Expense
2. Read All Expenses
3. Update Expense
4. Delete Expense
0. Exit
Enter choice: 1
Enter category: Transportation
Enter amount: ₱ 45.50
  ✅ Added Transportation: ₱ 45.50

=============================
EXPENSE TRACKER for Cutie
=============================
1. Create Expense
2. Read All Expenses
3. Update Expense
4. Delete Expense
0. Exit
Enter choice: 2

--- EXPENSE HISTORY ---
[0] Food: ₱ 150.75
[1] Transportation: ₱ 45.50
-------------------------
TOTAL: ₱ 196.25

=============================
EXPENSE TRACKER for Cutie
=============================
1. Create Expense
2. Read All Expenses
3. Update Expense
4. Delete Expense
0. Exit
Enter choice: 3

Which record do you want to UPDATE?
[0] Food: ₱ 150.75
[1] Transportation: ₱ 45.50
Enter index: 0
New category: Lunch
New amount: ₱ 200.00
  ✅ Record updated!

=============================
EXPENSE TRACKER for Cutie
=============================
1. Create Expense
2. Read All Expenses
3. Update Expense
4. Delete Expense
0. Exit
Enter choice: 4

Which record do you want to DELETE?
[0] Lunch: ₱ 200.00
[1] Transportation: ₱ 45.50
Enter index: 1
  ❌ Record deleted!

=============================
EXPENSE TRACKER for Cutie
=============================
1. Create Expense
2. Read All Expenses
3. Update Expense
4. Delete Expense
0. Exit
Enter choice: 0

Goodbye, Cutie! 👋
```

---

### 📦 Key Classes

| Class Name | Purpose | Key Methods/Fields |
|------------|---------|-------------------|
| `ExpenseRecord` | Data model for individual expense entries | `amount`, `category`, `toString()` |
| `SimpleCalculatorManager` | Manages CRUD operations on expense list | `addAmount()`, `updateRecord()`, `deleteRecord()` |
| `SimpleExpenseCalculator` | Main program with user interface loop | `main()` method with switch-case menu |

---

## 👥 Contributors

| Name | Role |
|------|------|
| Fortich, Anthony Danielle | Code, Documentation & Reviser |
| Gahol, Kirk Denniel | Code & Documentation |
| Tenorio, Martin Emmanuel | Code & Documentation |

---

## 🙏 Acknowledgments

We sincerely thank our instructor especially Ma'am Alib for their guidance and essential support provided throughout this project. Furthermore, we extend our appreciation to our classmates and peers for their cooperation, feedback, and encouragement during the development phase.

---

## 📄 License

This project is for educational purposes as part of Bachelor of Science in Information Technology coursework.

---

## 💻 Full Source Code

### SimpleExpenseCalculator.java

```java
import java.util.ArrayList;
import java.util.List;
import java.util.Scanner;

class ExpenseRecord {
    public double amount;
    public String category;

    public ExpenseRecord(double amount, String category) {
        this.amount = amount;
        this.category = category;
    }

    @Override
    public String toString() {
        return category + ": ₱ " + String.format("%.2f", amount);
    }
}

class SimpleCalculatorManager {

    private List<ExpenseRecord> expenseHistory = new ArrayList<>();

    // CREATE
    public void addAmount(double amount, String category) {
        expenseHistory.add(new ExpenseRecord(amount, category));
        System.out.println("  ✅ Added " + category + ": ₱ " + String.format("%.2f", amount));
    }

    // READ
    public List<ExpenseRecord> getExpenseHistory() {
        return this.expenseHistory;
    }

    public double getTotalSpending() {
        double total = 0;
        for (ExpenseRecord x : expenseHistory) {
            total += x.amount;
        }
        return total;
    }

    // UPDATE
    public boolean updateRecord(int index, double newAmount, String newCategory) {
        if (index >= 0 && index < expenseHistory.size()) {
            ExpenseRecord r = expenseHistory.get(index);
            r.amount = newAmount;
            r.category = newCategory;
            return true;
        }
        return false;
    }

    // DELETE
    public boolean deleteRecord(int index) {
        if (index >= 0 && index < expenseHistory.size()) {
            expenseHistory.remove(index);
            return true;
        }
        return false;
    }
}

public class SimpleExpenseCalculator {

    public static void main(String[] args) {

        Scanner scanner = new Scanner(System.in);
        SimpleCalculatorManager manager = new SimpleCalculatorManager();

        int choice = -1;

        System.out.println("Welcome to the Expense Tracker!");
        System.out.print("Please enter your name : ");
        String userName = scanner.nextLine();

        while (choice != 0) {
            System.out.println("\n=============================");
            System.out.println("EXPENSE TRACKER for " + userName);
            System.out.println("=============================");
            System.out.println("1. Create Expense");
            System.out.println("2. Read All Expenses");
            System.out.println("3. Update Expense");
            System.out.println("4. Delete Expense");
            System.out.println("0. Exit");
            System.out.print("Enter choice: ");

            if (!scanner.hasNextInt()) {
                System.out.println("Invalid input.");
                scanner.next();
                continue;
            }

            choice = scanner.nextInt();
            scanner.nextLine();

            switch (choice) {

                case 1: // CREATE
                    System.out.print("Enter category: ");
                    String cat = scanner.nextLine();

                    System.out.print("Enter amount: ₱ ");
                    if (!scanner.hasNextDouble()) {
                        System.out.println("Invalid amount.");
                        scanner.next();
                        break;
                    }
                    double amt = scanner.nextDouble();
                    manager.addAmount(amt, cat);
                    scanner.nextLine();
                    break;

                case 2: // READ
                    System.out.println("\n--- EXPENSE HISTORY ---");
                    List<ExpenseRecord> history = manager.getExpenseHistory();

                    if (history.isEmpty()) {
                        System.out.println("No expenses recorded.");
                        break;
                    }

                    for (int i = 0; i < history.size(); i++) {
                        System.out.println("[" + i + "] " + history.get(i));
                    }

                    System.out.println("-------------------------");
                    System.out.println("TOTAL: ₱ " + String.format("%.2f", manager.getTotalSpending()));
                    break;

                case 3: // UPDATE
                    System.out.println("\nWhich record do you want to UPDATE?");
                    List<ExpenseRecord> listU = manager.getExpenseHistory();

                    if (listU.isEmpty()) {
                        System.out.println("No expenses to update.");
                        break;
                    }

                    for (int i = 0; i < listU.size(); i++) {
                        System.out.println("[" + i + "] " + listU.get(i));
                    }

                    System.out.print("Enter index: ");
                    int idxU = scanner.nextInt();
                    scanner.nextLine();

                    System.out.print("New category: ");
                    String newCat = scanner.nextLine();

                    System.out.print("New amount: ₱ ");
                    double newAmt = scanner.nextDouble();

                    if (manager.updateRecord(idxU, newAmt, newCat)) {
                        System.out.println("  ✅ Record updated!");
                    } else {
                        System.out.println("Invalid index!");
                    }
                    break;

                case 4: // DELETE
                    System.out.println("\nWhich record do you want to DELETE?");
                    List<ExpenseRecord> listD = manager.getExpenseHistory();

                    if (listD.isEmpty()) {
                        System.out.println("No expenses to delete.");
                        break;
                    }

                    for (int i = 0; i < listD.size(); i++) {
                        System.out.println("[" + i + "] " + listD.get(i));
                    }

                    System.out.print("Enter index: ");
                    int idxD = scanner.nextInt();

                    if (manager.deleteRecord(idxD)) {
                        System.out.println("  ❌ Record deleted!");
                    } else {
                        System.out.println("Invalid index!");
                    }
                    break;

                case 0:
                    System.out.println("\nGoodbye, " + userName + "! 👋");
                    break;

                default:
                    System.out.println("Invalid option.");
            }
        }

        scanner.close();
    }
}

```

---

## Made with ❤️ by Team one click-delete

---
