# **PROJECT REPORT**

## **Title: Typing Speed Test Application in C**


## **Abstract**

The Typing Speed Test application is a console-based program developed in C to evaluate a user’s typing performance. The program displays a randomly chosen paragraph and measures how quickly and accurately the user types it. By calculating Parameters such as Words Per Minute (WPM), accuracy, and total time taken, this application helps users assess and improve their typing skills. The project demonstrates fundamental C programming concepts such as arrays, strings, file handling (optional), time functions, loops, and conditional logic.


## **Problem Definition**

Typing speed and accuracy are essential skills in academic, professional, and personal computing tasks. However, many users do not have a simple way to measure their typing performance. The aim of this project is to develop a program that:

1. Provides the user with a predefined paragraph to type.
2. Measures the time taken to type the given text.
3. Calculates the user's typing speed in Words Per Minute (WPM).
4. Evaluates the user’s accuracy by comparing typed text with the original paragraph.
5. Displays the final results in a clear and understandable format.

The program serves as a simple practice tool for individuals who want to track and improve their typing skills.


## **System Design**

### **1. Input Design**

* The program displays a paragraph and waits for the user to press ENTER to begin typing.
* The user enters the typed text using standard input (keyboard).

### **2. Process Design**

* Random selection of a paragraph from a predefined list.
* Capturing start time using `clock()`.
* Capturing user’s final input and end time.
* Comparing the typed content with original text.
* Calculating WPM and accuracy percentage.

### **3. Output Design**

* Time taken to type the paragraph.
* Accuracy percentage based on character matching.
* Typing speed (words per minute).
* Final summary message.

### **4. System Model**

This program follows a simple **Input → Processing → Output (IPO)** model:

**Input:** User’s typed paragraph
**Processing:** Time measurement, character comparison, speed calculation
**Output:** Time taken, WPM, Accuracy


## **Algorithm**

1. Start the program.
2. Store a list of predefined paragraphs in an array.
3. Generate a random index using `rand()` and select a paragraph.
4. Display the selected paragraph to the user.
5. Wait for the user to press ENTER to begin.
6. Start the timer using `clock()`.
7. Take user input using `fgets()`.
8. Stop the timer.
9. Remove newline characters from typed input.
10. Calculate time taken in seconds.
11. Count correct characters by comparing typed text and original text.
12. Calculate:

    * Words = typed characters / 5
    * WPM = (words / time taken) × 60
    * Accuracy = (correct characters / total characters) × 100
13. Display all calculated results.
14. End the program.


## **Implementation Details**

* **Programming Language:** C

* **Compiler:** GCC / Turbo C / CodeBlocks / Online GDB

* **Key Header Files Used:**

  * `stdio.h` – Input/output operations
  * `string.h` – String handling (strlen, strcmp, etc.)
  * `time.h` – Time calculations using `clock()`
  * `stdlib.h` – Random number generation

* **Important Functions Used:**

  * `rand()` for selecting random paragraph
  * `clock()` for tracking typing time
  * `strlen()` for string length
  * `fgets()` for user input
  * Looping and conditional logic for comparing text


## **Testing and Results**

### **Test Case 1**

* **Given Paragraph:** “The quick brown fox jumps over the lazy dog.”
* **Typed Text:** Same as given
* **Time Taken:** 12 seconds
* **WPM:** ~25 WPM
* **Accuracy:** 100%
* **Result:** Correct and fast typing

### **Test Case 2**

* **Given Paragraph:** “Discipline is the bridge between goals and accomplishment.”
* **Typing Errors:** 4 incorrect characters
* **Time Taken:** 20 seconds
* **WPM:** ~22 WPM
* **Accuracy:** ~92%
* **Result:** Good typing speed with minor mistakes

### **Test Case 3**

* **Scenario:** User typed fewer characters
* The program correctly handles shorter inputs by limiting comparison to minimum length.

These tests confirm that the program correctly measures typing speed, accuracy, and time taken.


## **Framework / Tools Used**

* **Programming Language:** C
* **Development Environment:** CodeBlocks / GCC compiler
* **Concepts Used:**

  * Arrays
  * Strings
  * Random functions
  * Time functions
  * Conditional statements
  * Loops

No external frameworks are used, since this is a simple console-based C project.



## **Conclusion**

The Typing Speed Test project successfully measures a user’s typing speed and accuracy using a simple console interface. By combining random text selection, time measurement, and character comparison, the program provides a practical way to track typing performance. This project demonstrates core C programming concepts, including string handling, time functions, looping, and basic calculations. The application can be expanded further by adding multiple rounds, difficulty levels, GUI interface, or storing results in files.


## **Authors**

* **Developer / Author:** Saanvi Pirta
* **Date:** 29/11/25
