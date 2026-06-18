# Interactive Math Quiz Game (C++)

A dynamic command-line quiz application built in C++ that generates mathematical operations based on user-selected difficulty levels and operation types. This project highlights advanced structured programming, dynamic state tracking, and algorithm design.

## 🚀 Features
* **Customizable Quiz Length:** Users can specify the exact number of questions they want to tackle.
* **Dynamic Difficulty Scaling:** Supports three fixed difficulty tiers (Easy, Medium, Hard) alongside a "Mix Level" option that randomizes numbers within negative and positive boundaries dynamically.
* **Diverse Arithmetic Operations:** Covers Addition, Subtraction, Multiplication, Division, and a "Mix Operations" mode for comprehensive mathematical testing.
* **Robust State Management:** Tracks individual properties for up to 100 questions within a single session, capturing user answers, real answers, and operator symbols.
* **Real-time UX Feedback:** Adapts console background colors upon submitting answers (Green for Right, Red with a buzzer alert for Wrong) and calculates a final Pass/Fail grade evaluation.

## 🛠️ Concepts & Technical Skills Applied
* **Composite Data Structures:** Leveraged arrays of structs (`stQuestion questionList[100]`) within a master controller struct (`stQuiz`) to manage full game memory states.
* **Conditional Logic & Enumerations:** Extensively used nested `switch-case` blocks powered by robust user-defined `enum` architectures to resolve complex operator-level logic.
* **Algorithmic Math Generation:** Utilized customized range-mapping algorithms coupled with pseudo-random seed engines (`srand(time)`) to supply endless question variation.
* **Reference Parameters:** Optimized execution memory footprint by passing complex structure footprints through reference pointers (`stQuiz& quiz`).

## 💻 How to Run
1. Clone the repository or download the source code.
2. Open the file in any C++ IDE (like Visual Studio).
3. Compile and run the `main.cpp` file.