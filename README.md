# Quiz and Score Management System

## Project Information
- **Project Title:** Quiz and Score Management System
- **Team Name:** Error 404
- **Batch No.:** 44
- **Team Members:**
  1. Niharika Shaily
  2. Kaushik Dubey
  3. Bhumit Juneja

## Problem Statement
Build a command-line quiz application that presents multiple-choice questions and calculates the participant's score.

### Requirements
- Store at least five questions, each with four options and a correct answer.
- Display questions one by one and accept the participant's answer.
- Award marks for correct answers and optionally deduct marks for incorrect answers.
- Display the final score, percentage, and performance category.

**Expected Output:** Quiz interface, score report, and final result.

## Objectives
1. Develop an interactive command-line quiz using the C programming language.
2. Store multiple-choice questions, options, and correct answers in a structured form.
3. Accept and validate participant answers.
4. Calculate scores automatically using positive and negative marking.
5. Display correct/incorrect counts, final score, percentage, and performance category.
6. Demonstrate fundamental C programming concepts in a practical application.

## Key Features
- Five multiple-choice questions with four options each.
- Participant name input and personalized result report.
- Questions displayed sequentially.
- Case-insensitive answers (`a` and `A` are both accepted).
- Input validation: only A, B, C, or D is accepted.
- **+4 marks** for each correct answer.
- **-1 mark** for each incorrect answer.
- Score is prevented from becoming negative in the final report.
- Automatic percentage calculation.
- Performance categories:
  - 80% and above: **Excellent**
  - 60% to below 80%: **Good**
  - 40% to below 60%: **Average**
  - Below 40%: **Needs Improvement**

## Algorithm
1. Start the program.
2. Store five questions, four options per question, and the correct answer using a structure.
3. Read the participant's name.
4. Initialize `score`, `correct`, and `wrong` to zero.
5. Repeat for every question:
   - Display the question and its four options.
   - Accept the participant's answer.
   - Convert the answer to uppercase.
   - If the input is not A-D, ask again.
   - Compare the answer with the stored correct answer.
   - If correct, add 4 marks and increment the correct count.
   - Otherwise, deduct 1 mark and increment the wrong count.
6. If the final score is below zero, set it to zero.
7. Calculate percentage: `(score / maximum score) * 100`.
8. Determine the performance category from the percentage.
9. Display the participant's score report and final result.
10. Stop.

## Pseudocode
```text
START
    Store 5 questions, options, and correct answers
    INPUT participant name
    score = 0
    correct = 0
    wrong = 0

    FOR each question
        DISPLAY question and 4 options
        INPUT answer
        CONVERT answer to uppercase

        WHILE answer is not A, B, C, or D
            DISPLAY invalid input message
            INPUT answer again
        END WHILE

        IF answer equals correct answer THEN
            score = score + 4
            correct = correct + 1
        ELSE
            score = score - 1
            wrong = wrong + 1
        END IF
    END FOR

    IF score < 0 THEN
        score = 0
    END IF

    percentage = (score / maximum_score) * 100

    IF percentage >= 80
        category = "Excellent"
    ELSE IF percentage >= 60
        category = "Good"
    ELSE IF percentage >= 40
        category = "Average"
    ELSE
        category = "Needs Improvement"
    END IF

    DISPLAY score, percentage, and category
STOP
```

## Flowchart


```mermaid
flowchart TD
    A([Start]) --> B[Initialize questions and score]
    B --> C[Input participant name]
    C --> D[Display next question and options]
    D --> E[Input answer]
    E --> F{Answer A-D?}
    F -- No --> E
    F -- Yes --> G{Correct?}
    G -- Yes --> H[Add 4 marks; correct++]
    G -- No --> I[Deduct 1 mark; wrong++]
    H --> J{More questions?}
    I --> J
    J -- Yes --> D
    J -- No --> K[Calculate percentage]
    K --> L[Determine performance category]
    L --> M[Display score report]
    M --> N([End])
```

## C Programming Concepts Used
- **Structures:** A `Question` structure stores each question, its four options, and correct answer.
- **Arrays:** An array of structures stores all quiz questions.
- **Strings:** Character arrays store questions, options, and participant name.
- **Loops:** `for` loops display questions/options; `do-while` validates input.
- **Conditional statements:** `if`, `else if`, and `else` check answers and determine performance.
- **Functions from standard libraries:** `printf`, `scanf`, `fgets`, `strcspn`, and `toupper`.
- **Constants/macros:** `#define` is used for question count and marking rules.
- **Type casting:** Used for accurate floating-point percentage calculation.

## Files in the Repository
```text
Quiz_Score_Management_System/
|-- quiz_score_management.c
|-- README.md
|-- flowchart.png
|-- sample_output.txt
`-- Quiz_Score_Management_Presentation.pptx
```

## Compilation and Execution
### Using GCC
```bash
gcc quiz_score_management.c -o quiz
./quiz
```

### On Windows Command Prompt with GCC/MinGW
```text
gcc quiz_score_management.c -o quiz.exe
quiz.exe
```

### Using Visual Studio Code
1. Install a C compiler such as GCC/MinGW and the C/C++ extension.
2. Open the repository folder in VS Code.
3. Open `quiz_score_management.c`.
4. Open the integrated terminal.
5. Compile using `gcc quiz_score_management.c -o quiz.exe`.
6. Run using `quiz.exe` (or `./quiz.exe` depending on the terminal).

## Sample Test Cases

### Test Case 1 - All Correct
**Input answers:** B, C, C, C, A

**Expected:**
```text
Correct     : 5
Incorrect   : 0
Final Score : 20/20
Percentage  : 100.00%
Performance : Excellent
```
**Actual:** Matches expected output.

### Test Case 2 - Four Correct, One Wrong
**Input answers:** B, C, C, C, B

**Expected:**
```text
Correct     : 4
Incorrect   : 1
Final Score : 15/20
Percentage  : 75.00%
Performance : Good
```
**Actual:** Matches expected output.

### Test Case 3 - Three Correct, Two Wrong
**Input answers:** B, C, C, A, B

**Expected:**
```text
Correct     : 3
Incorrect   : 2
Final Score : 10/20
Percentage  : 50.00%
Performance : Average
```
**Actual:** Matches expected output.

### Test Case 4 - One Correct, Four Wrong
**Input answers:** B, A, A, A, B

**Expected:**
```text
Correct     : 1
Incorrect   : 4
Final Score : 0/20
Percentage  : 0.00%
Performance : Needs Improvement
```
**Actual:** Matches expected output.

## Conclusion
The Quiz and Score Management System provides a simple and effective command-line solution for conducting a multiple-choice quiz. It stores questions in a structured format, validates user input, evaluates answers automatically, applies positive and negative marking, calculates the final percentage, and assigns a performance category. The project demonstrates practical use of structures, arrays, strings, loops, conditional statements, and standard C library functions.
