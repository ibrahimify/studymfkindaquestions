--> Step 1: Download all the slides (ALL means ALL)


--> Step 2: Give this command to LLM (whatever you prefer)

[Command]
Return the output EXCLUSIVELY as a valid JSON array of objects. Do not use Markdown formatting like json or in the output, just the raw array. Use the following strict schema:

id: A unique string identifier (e.g., "q_topic_1") (make sure each id differs from each question, and each set of questions should have a completely uniqe id for each question that is different from each set).type: Must be exactly "All-or-Nothing" (multiple correct answers) OR "Relational Analysis" (single correct answer).question: The text of the question.options: An object with keys "A", "B", "C", "D", etc., and string values for each option.correct_answers: An array of the correct key(s) (e.g., ["A", "C"] or ["B"]).justification: A detailed brief explanation of why the answer is correct or wrong"

--> Step 3: Attach the mock exam so it can understand what kind of confusing things professor use to confuses you. 

--> Step 4: 
Since it will remember the above command, cos LLMs are smart (unlike you (until now)), 

Give 2 SLIDES and a prompt : "Hey, could you extract these PDFs and make 40 questions based on the above format, do not miss any topic, any keyword written there (use exact namings for those keywords), DO NOT MISS DIAGRAMS, or any TEXT you might think might not be very useful, make the questions in 3 Levels mixed of (Extremely hard and tricky, medium, very obvious that my brain thinks maybe its a true or false but professor could never give me that easy so I doubt it in the exam). 
