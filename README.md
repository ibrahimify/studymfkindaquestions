# Exam Dashboard

This was made for learning purposes to deal with the shitty questions professors make to confuse us and test our luck rather than our knowledge. Especially for the Software Engineering course at BME.

Follow 4 simple steps below to turn your slides into exam style questions and test your knowledge just like professors do in the exam.

<p align="center">
  <a href="https://github.com/ibrahimify/studymfkindaquestions/archive/refs/heads/main.zip">
    <img src="https://img.shields.io/badge/DOWNLOAD_ALL_FILES_(ZIP)-0b57d0?style=for-the-badge&logo=github&logoColor=white" height="52" alt="Download all files as ZIP" />
  </a>
</p>
<p align="center">
  <sub>No Git needed. Click to download the ZIP, unzip it, and open <code>STUDY_MF KIND OF QUESTIONS.html</code> in your browser.</sub></br>
  <sub>Read <code>how to use the tool.txt</code> attached in the zip or read the steps below.</sub>
  
</p>


## How to Use

### Step 1
Download all the slides (ALL means ALL)

### Step 2
Give this command to LLM (whatever you prefer)

```text
Return the output EXCLUSIVELY as a valid JSON array of objects. Do not use Markdown formatting like json or in the output, just the raw array. Use the following strict schema:

id: A unique string identifier (e.g., "q_topic_1") (make sure each id differs from each question, and each set of questions should have a completely uniqe id for each question that is different from each set).type: Must be exactly "All-or-Nothing" (multiple correct answers) OR "Relational Analysis" (single correct answer).question: The text of the question.options: An object with keys "A", "B", "C", "D", etc., and string values for each option.correct_answers: An array of the correct key(s) (e.g., ["A", "C"] or ["B"]).justification: A detailed brief explanation of why the answer is correct or wrong"
```

### Step 3
Attach the mock exam so it can understand what kind of confusing things professor use to confuses you.

### Step 4
Since it will remember the above command, cos LLMs are smart (unlike you (until now)),

Give 2 SLIDES and a prompt:

```text
Hey, could you extract these PDFs and make 40 questions based on the above format, do not miss any topic, any keyword written there (use exact namings for those keywords), DO NOT MISS DIAGRAMS, or any TEXT you might think might not be very useful, make the questions in 3 Levels mixed of (Extremely hard and tricky, medium, very obvious that my brain thinks maybe its a true or false but professor could never give me that easy so I doubt it in the exam).
```

> Open `STUDY_MF KIND OF QUESTIONS.html` in your browser, click **Import Questions**, name your deck, and paste the raw JSON array.

---

## Question Types (`AoN` & `RelA`)

- The following task types may occur.
  - **`AoN`**: All-or-nothing questions. Mark all correct answers. Points are awarded only if all correct answers are selected.
  - **`RelA`**: Relation analysis. Answer the question based on the following key. Mark at most one letter per statement.
    - **`A (+ -)`**: The first part of the statement is true, the second part is false.
    - **`B (- +)`**: The first part is false, the second part is true.
    - **`C (+ + -)`**: Both parts are true, but the implication itself is false.
    - **`D (+ + +)`**: Both parts are true, and the implication is also true.
    - **`E (- -)`**: Both parts are false.



---

If you like the effort, at least leave a ⭐ star on this repo.
