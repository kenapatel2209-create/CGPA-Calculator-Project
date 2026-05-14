# CGPA-Calculator-Project
# 1 Introduction
This project is a simple CGPA (Cumulative Grade Point Average) calculator built in C++. It computes a student’s CGPA based on fixed‑subject grades and credit points, following a typical Indian college‑style grading system where each letter grade (A, B, C, D, F) maps to a numeric grade point (10, 8, 6, 4, 0).

The program is designed as a console‑based mini‑project to help students understand how CGPA is calculated from credit‑weighted subject grades, and to practice basic object‑oriented programming in C++.

# 2 Features
- Predefined list of 7 subjects:

 DSA, OOPs, DBMS, Communication Skill, Financial Literacy, Computer Architecture, Mathematics.

- User enters:

 Credit points for each subject.

 Grade (A, B, C, D, F).

- The program:

Converts each grade to a numeric grade point (A=10, B=8, C=6, D=4, F=0).

Calculates total credits and total grade points.

- Computes the final CGPA using the formula:

 CGPA
=
Total Grade Points
Total Credits
CGPA= 
Total Credits
Total Grade Points
​
 
- Displays:

A neat table of subject, credit, grade, and grade point.

Total subjects, total credits, total grade points, and final CGPA.

Performance label (Excellent, Very Good, Good, Average, or Needs Improvement) based on CGPA value.

# 3 OOP Concepts Used
The code uses basic object‑oriented programming (OOP) concepts, making it suitable for a beginner‑level C++ project:

- Class & Object:

A single class CGPACalculator encapsulates all data and functions.

One object c1 is created in main() to run the calculator.

- Encapsulation:

Data members (subjectName, creditPoint, grade, gradeValue, totalCredits, totalGradePoints, cgpa) are kept private.

Functions (getGradeValue, inputData, calculateCGPA, displayResult) are public, controlling how data is accessed and modified.

- Abstraction:

The getGradeValue(char g) method hides the internal mapping of grades (A→10, B→8, etc.), so the user only sees the result.

Main logic (calculateCGPA, displayResult) is abstracted into separate methods, keeping the class organized.

# 4 Conclusion
This CGPA Calculator is a beginner‑friendly C++ OOP project that demonstrates how a small academic tool can be implemented using encapsulation and abstraction. It is ideal for college assignments, mini‑projects, or as a starting point for more advanced grading‑system programs (like multi‑semester CGPA or file‑based storage).
