# Batch27_Team10_QuizSystem
# Quiz and Score Management System

## Problem Statement
Create a simple menu-driven quiz program in C that takes the participant's name, reads questions from subject text files, checks answers, calculates the score (with normal or negative marking), and saves the result in a file.

---

## Team Details
* **Batch:** 27
* **Team Members:**
  1. Sanvi Singh – 590032128
  2. Rucham Pandey – 590042395
  3. Kriti Pandey – 590037605

---

## Objectives & Features
* **Main Menu:** Gives 3 simple options—Start Quiz, View Previous Results, and Exit.
* **Participant Details:** Takes the user's name at the start and shows it on the final report card.
* **3 Subject Files:** Reads 20 questions each from `physics.txt`, `maths.txt`, and `computer.txt`.
* **Custom Question Count:** User can choose how many questions (`1` to `20`) to attempt.
* **Two Scoring Modes:** Normal mode (`+1` for right, `0` for wrong) and Negative mode (`+1` for right, `-0.25` for wrong).
* **Easy Input Handling:** Converts small letters (`a, b, c, d`) to capital (`A, B, C, D`) and asks again if a wrong option is entered.
* **Save Results:** Saves every quiz score with name and attempted questions in `results.txt`.

---

## C Programming Concepts Used
* **File Handling (`FILE *fp`):** Used `fopen()`, `fgets()`, `fscanf()`, `fprintf()`, and `fclose()` to read questions and save results.
* **Structure (`struct Question`):** Used to store each question, its 4 options, and the correct answer together.
* **Array (`quiz[20]`):** Used to store all 20 questions loaded from the text file.
* **Loops (`while` and `for`):** Used to repeat the main menu, ask questions one by one, and check valid options.
* **Conditions (`if-else` and `switch-case`):** Used to check menu choices, scoring modes, right/wrong answers, and final grade.

---

## Algorithm
1. **Step 1:** Start the program.
2. **Step 2:** Show the Main Menu (`1. Start Quiz`, `2. View Previous Results`, `3. Exit`) and take `mainCh`.
3. **Step 3:** If `mainCh` is `3`, stop the program.
4. **Step 4:** If `mainCh` is `2`, open `results.txt`, print all saved scores, close the file, and go back to the menu.
5. **Step 5:** If `mainCh` is `1`, set `score = 0` and take the user's `name`.
6. **Step 6:** Ask the user to choose a subject (`1. Physics`, `2. Maths`, `3. Computer`) and open its `.txt` file. If choice is wrong or file is missing, go back to the menu.
7. **Step 7:** Read 20 questions from the file into the `quiz` array and close the file.
8. **Step 8:** Ask how many questions to attempt (`numQ` from `1` to `20`) and choose the scoring mode (`1` Normal or `2` Negative).
9. **Step 9:** Run a loop `numQ` times:
   * Show one question and its 4 options (`A, B, C, D`).
   * Take `userAns`, change small letters to capital, and repeat until `A, B, C, or D` is entered.
   * If `userAns` is right, add `1.0` to `score`; if wrong and negative mode is on, subtract `0.25`.
10. **Step 10:** If `score` is less than `0`, make it `0.0`. Calculate `percentage = (score / numQ) * 100`.
11. **Step 11:** Print the Final Report (Name, Subject, Attempted Questions, Score, Percentage, and Grade).
12. **Step 12:** Save the result in `results.txt` and go back to the Main Menu.

---

## Pseudocode
```text
START
    REPEAT
        SHOW Main Menu (1. Start Quiz, 2. View Results, 3. Exit)
        INPUT mainCh

        IF mainCh == 3 THEN
            EXIT program

        ELSE IF mainCh == 2 THEN
            OPEN "results.txt" and PRINT all saved results
            CLOSE file

        ELSE IF mainCh == 1 THEN
            SET score = 0
            INPUT name
            INPUT subject choice subCh (1-3)
            OPEN respective file (physics.txt, maths.txt, or computer.txt)
            READ 20 questions into quiz array and CLOSE file

            INPUT number of questions numQ (1-20)
            INPUT scoring mode modeCh (1 Normal, 2 Negative)

            FOR q = 0 to numQ - 1 DO
                DISPLAY question and options A, B, C, D
                INPUT userAns (convert to capital; repeat until A, B, C, or D)

                IF userAns == correct answer THEN
                    score = score + 1.0
                ELSE IF modeCh == 2 THEN
                    score = score - 0.25
                ENDIF
            ENDFOR

            IF score < 0 THEN score = 0
            percentage = (score / numQ) * 100
            PRINT Name, Subject, Attempted, Score, Percentage, and Grade
            SAVE result in "results.txt"
        ENDIF
    UNTIL mainCh == 3
END
```

---

## Flowchart
![Flowchart](Flowchart.png)

---

## Instructions to Compile and Execute
*(Keep `Hackathon_QuizSystem.c`, `physics.txt`, `maths.txt`, and `computer.txt` in the same folder.)*

1. **Compile:** `gcc Hackathon_QuizSystem.c -o Hackathon_QuizSystem.out`
2. **Run (Windows):** `Hackathon_QuizSystem.out`
3. **Run (Linux/Mac):** `Hackathon_QuizSystem`

---

## Sample Test Cases

| Test Case ID | Test Type | Input Given | Expected Output | Actual Output | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **TC-01** | **Normal Input (All Correct)** | Menu: `1`, Name: `Riya`, Subject: `1` (Physics)<br>Questions: `5`, Mode: `1` (Normal)<br>Answers: `B, A, C, D, B` | Name: `Riya`, Attempted: `5`<br>Score: `5.00 / 5.00` (`100.00%`)<br>Performance: `Excellent` | Name: `Riya`, Attempted: `5`<br>Score: `5.00 / 5.00`<br>Performance: `Excellent` | Pass |
| **TC-02** | **Normal Input (Negative Marking)** | Menu: `1`, Name: `Jai`, Subject: `3` (Computer)<br>Questions: `5`, Mode: `2` (Negative)<br>Answers: `B, C, A, A, B` (3 Right, 2 Wrong) | Name: `Jai`, Attempted: `5`<br>Score: `2.50 / 5.00` (`50.00%`)<br>Performance: `Average` | Name: `Jai`, Attempted: `5`<br>Score: `2.50 / 5.00`<br>Performance: `Average` | Pass |
| **TC-03** | **Boundary Case (All Wrong)** | Menu: `1`, Name: `Samarth`, Subject: `2` (Maths)<br>Questions: `5`, Mode: `2` (Negative)<br>Answers: `A, A, A, A, A` (All Wrong) | `-1.25` becomes `0.00 / 5.00`<br>Percentage: `0.00%`<br>Performance: `Needs Improvement` | Score: `0.00 / 5.00`<br>Percentage: `0.00%`<br>Performance: `Needs Improvement` | Pass |
| **TC-04** | **Invalid Input** | Questions: `25` (valid: `1-20`)<br>Option: `Z` (then `B`) | Rejects `25` and asks again on `Z` until `B` is entered | Rejects `25` and re-prompts on `Z` | Pass |
| **TC-05** | **View Saved Results & Exit** | Menu: `2` (View Results)<br>Menu: `3` (Exit) | Shows old scores with names from `results.txt` and exits | Displays saved history and exits | Pass |
