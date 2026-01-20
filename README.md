# HTML and CSS Fundamentals Using Selectors  
## Student Profile Web Page

---

## 
 Lab Overview

This lab assignment focuses on strengthening the understanding of basic HTML structure and Cascading Style Sheets (CSS) using selectors. The task involves creating a **Student Profile Web Page** using semantic HTML elements and applying styles strictly through an external CSS file.

Advanced CSS techniques and scripting languages are intentionally excluded to maintain focus on foundational concepts.

---

##  Learning Objectives

By completing this lab, the following objectives were achieved:

- Created a well-structured HTML document
- Used semantic HTML elements correctly
- Applied CSS using:
  - Element selectors
  - Class selectors
  - ID selectors
  - Group selectors
  - Descendant selectors
  - Universal selector
- Maintained separation between content and presentation
- Inspected and analyzed applied CSS using browser developer tools

---

## 🛠 Tools and Technologies Used

- **Code Editor:** Visual Studio Code  
- **Web Browser:** Google Chrome  

---

##  Folder Structure

student-profile/
│
├── index.html
├── style.css
└── README.md


---

##  Description of Web Page

The Student Profile Web Page includes the following sections:

- **Header Section**
  - College name
  - Page title

- **Student Information Section**
  - Student name
  - Roll number
  - Program
  - Semester

- **Course Information Section**
  - List of enrolled courses

- **Hobbies Section**
  - List of hobbies

- **Contact Information Section**
  - Email address
  - Phone number

- **Footer Section**
  - Copyright information

Semantic elements such as `<header>`, `<main>`, `<section>`, and `<footer>` are used throughout the document.

---

## CSS Selector Usage

The following CSS selectors were used in this assignment:

- **Universal Selector (`*`)**  
  Used to reset default margin and padding.

- **Element Selectors (`body`, `h1`, `p`)**  
  Used for general styling of text and page background.

- **Class Selector (`.section-box`)**  
  Applied to multiple sections to add border, padding, margin, and background color.

- **ID Selector (`#student-name`)**  
  Used to uniquely style the student’s name.

- **Group Selector (`h2, h3`)**  
  Applied common styles to headings.

- **Descendant Selectors (`.course-list li`, `.hobby-list li`)**  
  Used to style list items differently inside course and hobby lists.

All CSS is written in an **external stylesheet (`style.css`)**.  
No inline or internal CSS is used.

---

##  Inspection and Analysis Task

The web page was inspected using the browser’s **Developer Tools**.

- **Class Selector Identified:**  
  The `section-box` class applied to multiple `<section>` elements.

- **ID Selector Identified:**  
  The `student-name` ID applied to the student name paragraph.

These identified elements are documented using **HTML comments** inside `index.html` as required.

---

##  Screenshots

The following screenshots are included in this repository:

1. Full view of the Student Profile Web Page
2. Developer Tools showing class selector usage
3. Developer Tools showing ID selector usage

*(Screenshots are attached in the repository for verification.)*

---

##  Constraints Followed

- No inline CSS
- No internal `<style>` tags
- No JavaScript
- No advanced CSS features (Flexbox, Grid, Media Queries, animations)

All constraints mentioned in the lab instructions were strictly followed.

---

##  Evaluation Criteria Alignment

| Criteria                         | Status |
|----------------------------------|--------|
| HTML Structure and Semantics     | ✅     |
| CSS Selector Usage               | ✅     |
| Inspection Task Completion       | ✅     |
| Code Organization & Readability  | ✅     |

---

##  Expected Learning Outcome

This lab provided hands-on experience in writing clean, structured HTML and applying CSS selectors effectively. It helped build a strong foundation for understanding styling concepts required for advanced web development topics in future labs.

---

##  Academic Integrity Declaration

This assignment is my original work. No code was copied or shared with others. All content follows the academic integrity guidelines provided.

---

© 2026 PCPS College. All Rights Reserved.
