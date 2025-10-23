# ICS-Quadratic-Grader

A single-file web application that solves quadratic equations and converts numeric scores to letter grades.

## Description

This web application provides two main calculators:

1. **Quadratic Equation Solver**: Solves equations in the form ax² + bx + c = 0
   - Calculates the discriminant
   - Determines the nature of roots (real, repeated, or complex)
   - Displays the roots with proper formatting

2. **Grade Calculator**: Converts numeric scores (0-100) to letter grades
   - Uses the following grade scale:
     - A+: 85-100
     - A: 75-84
     - B+: 65-74
     - B: 60-64
     - C+: 55-59
     - C: 50-54
     - D: 0-49

## How to Run

### Method 1: Offline (Double-click)
Simply double-click the `index.html` file to open it in your default web browser.

### Method 2: Online (GitHub Pages)
1. Go to your repository settings
2. Navigate to Pages section
3. Select the main branch as source
4. Your page will be available at: `https://yourusername.github.io/ICS-Quadratic-Grader-Surname-Firstname/`

## Test Cases

### Quadratic Equation Solver

**Test Case 1: Two distinct real roots**
- Input: a = 1, b = -5, c = 6
- Expected: D = 1, Roots: x₁ = 3, x₂ = 2

**Test Case 2: One repeated root**
- Input: a = 1, b = -4, c = 4
- Expected: D = 0, Root: x = 2

**Test Case 3: Two complex conjugate roots**
- Input: a = 1, b = 0, c = 4
- Expected: D = -16, Roots: x = ±2i

**Test Case 4: Invalid input (a = 0)**
- Input: a = 0, b = 2, c = 3
- Expected: Error message "Coefficient a cannot be zero"

### Grade Calculator

**Test Case 1: Boundary values**
- Input: 85 → Expected: A+
- Input: 84 → Expected: A
- Input: 75 → Expected: A
- Input: 74 → Expected: B+
- Input: 65 → Expected: B+
- Input: 64 → Expected: B
- Input: 60 → Expected: B
- Input: 59 → Expected: C+
- Input: 55 → Expected: C+
- Input: 54 → Expected: C
- Input: 50 → Expected: C
- Input: 49 → Expected: D
- Input: 0 → Expected: D
- Input: 100 → Expected: A+

**Test Case 2: Out of range**
- Input: 101 → Expected: Error message
- Input: -1 → Expected: Error message

**Test Case 3: Invalid input**
- Input: (empty) → Expected: Error message
- Input: "abc" → Expected: Error message

## Features

- ✅ Single HTML file (runs completely offline)
- ✅ Clean, responsive interface
- ✅ Input validation with clear error messages
- ✅ Accurate mathematical calculations
- ✅ Reset/Clear buttons for easy reuse
- ✅ Mobile-friendly design

## Technologies Used

- HTML5
- CSS3 (inline styles)
- Vanilla JavaScript (no external libraries)

## Author

ICT251 Web Technologies Assignment
