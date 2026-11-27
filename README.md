# Basic Math Quiz Randomizer

A Java console quiz that generates **random multiple-choice math questions**, scores your answers, and **saves every attempt** as both a readable report and a saved file you can reload to retake the same quiz later.

Built as the final project for my self-study lesson on **File I/O and Serialization** in Java.

---

## Features

- **Random questions:** addition, subtraction, multiplication and division using numbers from 1 to 500.
- **Choose your quiz size:** pick how many questions you want (1 to 100).
- **Multiple choice (A–D):** three wrong answers are generated close to the correct one (within ±10), with no duplicate choices.
- **Skip or end early:** press **E** to skip a question or **F** to end the quiz (remaining questions are marked as skipped).
- **Results screen:** your score plus a ✅ / ❌ for every question.
- **Automatic saving:** every attempt is saved in its own folder inside `Logs/`:
    - `Questions.txt`: a readable report with every question, the correct answer and your answer.
    - `QuizObject.ser`: the saved quiz object (Java serialization).
- **Retake old quizzes:** load any saved quiz from your history and answer the same questions again.
- **Smart log numbering:** if a log folder is deleted, the next quiz fills the gap (for example, `Log01`) instead of skipping numbers.
- **Input validation:** invalid letters, non-number input and out-of-range choices are caught with clear error messages.

---

## Java Concepts Used

| Concept | Where it's used |
|---------|-----------------|
| **File I/O** | `BufferedWriter` / `FileWriter` write each quiz report to `Questions.txt` |
| **Serialization** | `ObjectOutputStream` / `ObjectInputStream` save and load quiz objects (`.ser` files) |
| **File & folder handling** | `File`, `mkdir()`, `listFiles()` manage the `Logs/` folders |
| **Packages** | Code is organized into `Classes` and `Exceptions` packages |
| **Custom exceptions** | Skip, finish, invalid choice and "no logs" cases |
| **Static nested classes** | `BasicMathQuiz.Question` |
| **HashSet & regular expressions** | Find which `Log##` folder numbers are free |
| **Random, arrays, ternary operators, switch** | Question generation, answer checking and output |

---

## Project Structure

```
Basic-Math-Quiz-Randomizer/
├── Main.java                                   # Entry point: menus, quiz flow and user input
├── Classes/
│   └── BasicMathQuiz.java                      # Quiz logic, logging, saving/loading
│                                               #   (includes the Question class)
├── Exceptions/
│   ├── FinishQuizException.java                # User ends the quiz early (F)
│   ├── InvalidQuestionChoiceException.java     # Answer isn't A–F
│   ├── NoLogsException.java                    # No saved quizzes to load
│   └── SkipQuizException.java                  # User skips a question (E)
└── Logs/                                       # Created automatically when you finish a quiz
    └── Log00/
        ├── Questions.txt
        └── QuizObject.ser
```

---

## How to Run

### Step 1: Install Java
You need the **Java Development Kit (JDK) 17 or newer**.

1. If you don't have it, download a free JDK from [Adoptium](https://adoptium.net/) and install it. Use the default options; on Windows, make sure **"Set JAVA_HOME"** and **"Add to PATH"** are checked.
2. Check that it worked by opening a terminal and running:
   ```bash
   java -version
   javac -version
   ```
   Both should print a version number (17 or higher). If you see "not recognized" or "command not found," see [Troubleshooting](#troubleshooting).

### Step 2: Download the project
Choose one:

- **With Git:**
  ```bash
  git clone https://github.com/KirisutoK/Basic-Math-Quiz-Randomizer.git
  cd Basic-Math-Quiz-Randomizer
  ```
- **Without Git:** on this page, click the green **Code** button → **Download ZIP**, then unzip it.

### Step 3: Run it

> **Important:** run the program **from the project folder**. The `Logs/` folder is created wherever the program is started, so starting it from another folder will save your quizzes in the wrong place.

#### Option A: IntelliJ IDEA
1. Open IntelliJ → **File → Open** → select the **Basic-Math-Quiz-Randomizer** folder → **OK**.
2. If IntelliJ asks for a JDK (a yellow bar at the top), click **Setup SDK** and choose the JDK you installed.
3. In the Project panel on the left, right-click **Main.java** → **Run 'Main.main()'**.
4. The program starts in the **Run** window at the bottom. Click inside it to type your answers.

#### Option B: VS Code
1. Install the **Extension Pack for Java** from the Extensions tab.
2. **File → Open Folder** → select the **Basic-Math-Quiz-Randomizer** folder.
3. Open **Main.java** and click **Run** above the `main` method.
4. Type your answers in the **Terminal** panel at the bottom.

#### Option C: Command Line (CMD / PowerShell / Terminal)

**1. Open the command line**
- **Windows:** press the **Windows key**, type `cmd`, and press **Enter**.
- **macOS:** press **Cmd + Space**, type `Terminal`, and press **Enter**.

**2. Copy the path of the Basic-Math-Quiz-Randomizer folder**
- **Windows:** in File Explorer, right-click the **Basic-Math-Quiz-Randomizer** folder → **Copy as path**.
- **macOS:** in Finder, right-click the folder, hold **Option**, and click **Copy "Basic-Math-Quiz-Randomizer" as Pathname**.

**3. Go to the folder** with `cd`, then paste the path (keep the quotes in case the path has spaces):
```bash
cd "C:\Users\YourName\Downloads\Basic-Math-Quiz-Randomizer"
```
> **Windows:** if the folder is on a different drive (like `D:`), use `cd /d "D:\path\to\Basic-Math-Quiz-Randomizer"`.

**4. Compile** the code (turns the `.java` files into runnable `.class` files):
```bash
javac -encoding UTF-8 Main.java Classes/BasicMathQuiz.java Exceptions/FinishQuizException.java Exceptions/InvalidQuestionChoiceException.java Exceptions/NoLogsException.java Exceptions/SkipQuizException.java
```
If it worked, nothing is printed and new `.class` files appear in the folders.

**5. Run** the program:
```bash
java Main
```
You should see **QUIZ CONFIGURATIONS** and a prompt for your **Username**. After each quiz, choose **2. No** when asked to try again to exit.

### Troubleshooting

| Problem | Fix |
|---------|-----|
| `'java' / 'javac' is not recognized` or `command not found` | Java isn't installed or isn't on your PATH. Reinstall the JDK with "Add to PATH" checked, then **close and reopen** the terminal. |
| `cannot find symbol ... nextDouble(double)` | Your JDK is older than 17. Install JDK 17 or newer. |
| `error: package Classes does not exist` or `package Exceptions does not exist` | Make sure you're in the project folder and include **every** file from the compile command above. |
| `Could not find or load main class Main` | Run `java Main` from the same folder where you ran `javac`, and type `Main` exactly (capital M, no `.java`). |
| Borders, ✅ or ❌ show as `?` or strange symbols | Windows terminal encoding issue. Run `chcp 65001`, then `java Main` again. Using **Windows Terminal** instead of the old CMD window also helps. |
| Saved quizzes aren't showing up in history | You probably started the program from a different folder. `cd` into the project folder and run it again. |

---

## How to Use

1. Enter a **Username** and a **Range** (how many questions, 1–100).
2. For each question, type **A**, **B**, **C** or **D** and press **Enter**.
    - **E** skips the question.
    - **F** ends the quiz.
3. Check your **results**. The attempt is saved automatically in `Logs/`.
4. Choose **1. Yes** to play again, then:
    - **1. Create New Quiz** for new random questions, or
    - **2. Create Old Quiz** to pick a saved quiz from your history and retake it.

```
Question: 245+118 = ??
A. 357
B. 363
C. 368
D. 360

E. Skip Question
F. End Quiz
```

---

## Author

**Christ Aerjil C. Dampog**, Computer Information Systems student at Finger Lakes Community College
GitHub: [@KirisutoK](https://github.com/KirisutoK)