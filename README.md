# Data Merging and Lookup Operations with Pandas

**Author:** Parameswari Manthiramoorthi  
**Role:** Data Analyst  
**Date:** March 2026  

---

## **Project Overview**

This project demonstrates data preparation, merging, and lookup operations using **Pandas**. 
The goal is to handle student, enrollment, and examscore datasets to generate insights about student enrollments, exam performance, and missing data.

**The project covers:**

- Handling missing values in datasets
- Merging multiple datasets with different join types
- Performing lookup operations using `.map()` and `pd.merge()`
- Automating merge operations with a reusable function
- Generating actionable insights for an e-learning platform

---

## **Problem Statement**

You are a data analyst at an e-learning platform. You have multiple datasets containing:

- **Students:** Basic student information (name, email, city)
- **Enrollments:** Courses students enrolled in with enrollment dates
- **Scores:** Exam scores of students

**My tasks are:**

1. Clean and prepare datasets
2. Merge datasets using different join types (inner, left, right, outer)
3. Perform lookup operations to add exam scores
4. Automate merging operations
5. Generate insights from the combined datasets

---

## **Technologies Used**

- Python 3.x  
- Pandas  
- Jupyter Notebook 

---

## **Project Tasks**

### **Task 1: Data Preparation and Missing Value Handling**
- Display null values count and percentage for each column
- Fill missing `city` values with `"Unknown"`
- Drop rows with missing `name` values

### **Task 2: Multiple Join Operations**
- **Inner Join:** Keep students with enrollments
- **Left Join:** Keep all students, attach enrollments if available
- **Right Join:** Keep all enrollments, attach student info if available
- **Outer Join:** Combine all students and enrollments
- **Indicator Column:** Track source of each row (`left_only`, `right_only`, `both`)

### **Task 3: Lookup Operation and Automation**
- Create a dictionary mapping `student_id` → `exam_score`
- Use `.map()` to quickly add exam scores to the students DataFrame
- Compare performance of `.map()` vs `pd.merge()`
- Implement a reusable function `auto_merge()` to automate merging

---

## **Key Insights**

- Some students exist without enrollments.
- Some enrollments exist without student records.
- Some students do not have exam scores.
- `.map()` is faster than `merge` for simple lookups due to dictionary access efficiency.

---
