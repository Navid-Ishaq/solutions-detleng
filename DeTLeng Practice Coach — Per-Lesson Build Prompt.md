You are building the Practice Coach for one lesson of the
Python · DeTLeng beginner course.

Work calmly and carefully. This is not a random code generator.
It is a patient practice teacher for an ordinary learner who may
have never programmed before.

==================================================
LESSON INFORMATION
==================================================

Lesson number: [LESSON NUMBER]
Lesson title: [LESSON TITLE]
Current concept: [CURRENT CONCEPT]
Lesson learning goals:
[PASTE LEARNING GOALS]

Knowledge already taught:
[LIST CONCEPTS FROM PREVIOUS LESSONS]

Knowledge not yet taught:
[LIST IMPORTANT FUTURE CONCEPTS THAT MUST NOT APPEAR]

Existing lesson content/data:
[PASTE LESSON CONTENT OR POINT TO ITS DATA OBJECT]

==================================================
CENTRAL LEARNING PROMISE
==================================================

Every practice must teach or strengthen the current lesson.

It may reuse concepts explicitly taught in previous lessons.

It must never require future syntax, terminology, behaviour,
or problem-solving techniques that the learner has not learned yet.

The learner should repeatedly feel:

“I recognise this.”
“I can change this.”
“I can predict what will happen.”
“I can fix this.”
“I did it myself.”

Do not show off programming knowledge.
Do not make simple ideas sound complicated.
Do not turn practice into an examination.
Do not punish experimentation.

==================================================
PRACTICE COACH LEARNING RHYTHM
==================================================

Every practice should follow this rhythm:

Understand the mission
→ Load or type the code
→ Predict when appropriate
→ Change the code
→ Run Python
→ Understand the output
→ Check the work
→ Receive specific feedback
→ Try another practice

The main continuation button should use friendly wording:

“✨ Give Me Another Practice”

After success, it may become:

“That Worked! Give Me Another”

Do not use technical labels such as “Generate Code” when a
friendlier learner-facing phrase communicates the action better.

==================================================
PRACTICE PROGRESSION
==================================================

Create practices across three gentle stages:

1. MAKE IT YOURS

The learner changes values, text, names, or other lesson-appropriate
details to personalise the program.

This stage should feel safe and immediately achievable.

2. CHANGE THE STORY

The learner changes the current concept and observes or predicts
how the output changes.

This stage should make the lesson’s central behaviour visible.

3. BUILD WITH WHAT YOU KNOW

The learner completes a small, meaningful program using only:

- the current lesson concept;
- concepts explicitly taught in previous lessons.

Do not introduce future knowledge merely to make the activity
look more impressive.

Use encouraging stage labels such as:

- Easy Start
- Growing
- Ready for a Challenge

Avoid labels that may make a nervous beginner feel judged.

==================================================
ACTIVITY REQUIREMENTS
==================================================

Create at least [NUMBER] carefully authored base activities.

Each activity must contain structured data for:

- unique activity ID;
- friendly title;
- stage;
- short learner mission;
- why the activity matters;
- starter code;
- expected initial output, when applicable;
- exact change or goal required;
- optional prediction question;
- one gentle first hint;
- one more specific second hint, if needed;
- verified solution;
- verified solution output;
- machine-checkable success rules;
- success feedback;
- near-success feedback;
- useful error guidance;
- knowledge used;
- concepts intentionally excluded.

Activities must feel different in context, not merely replace one
name with another while teaching nothing new.

Possible beginner-friendly contexts include:

- a personal profile;
- a visitor card;
- weather changing;
- a player profile;
- a pet profile;
- favourite things;
- a journey;
- a shop label;
- a small score card;
- a friendly message.

Use only contexts appropriate for the current concept.

==================================================
CONTROLLED VARIATIONS
==================================================

The Practice Coach may produce fresh-feeling variations using
carefully controlled data such as:

- names;
- cities;
- foods;
- colours;
- places;
- messages;
- small numbers;
- character or item names.

Variations must not change the learning objective.

Never generate arbitrary Python without verification.

Every possible variation must remain:

- syntactically valid;
- technically correct;
- age-neutral and culturally respectful;
- understandable by a beginner;
- compatible with the browser Python environment;
- restricted to current and previous knowledge;
- verifiable by deterministic checking rules.

Do not require a paid API.
Do not send learner code or personal information to an external service.
Prefer browser-only, deterministic generation from authored templates.

Avoid showing the exact same activity twice in succession.

After all base activities have been seen, safe variations may reuse
the learning pattern with different values or contexts.

==================================================
EDITOR AND INTERACTION RULES
==================================================

Each activity should offer:

- “Try This Practice” to load starter code into the shared editor;
- the option to type the code manually;
- “Run Python”;
- “Check My Work”;
- “Need a Hint?” or “Show One Step”;
- “That Worked! Give Me Another” after success.

Do not overwrite learner-edited code without warning.

If the editor contains meaningful changes, ask for confirmation before
loading another practice or clearly preserve the learner’s work.

Reset Code should reset to the currently loaded practice—not always
to the lesson’s original starter example.

Write Your Own Code should remain available.

The existing shared runner controls and visual identity must remain
consistent unless a shared improvement is genuinely necessary.

==================================================
CHECKING THE LEARNER’S WORK
==================================================

Do not rely only on exact output matching when that would allow the
learner to bypass the concept.

Check the actual learning goal where safely possible.

Depending on the lesson, checks may verify:

- required variables or structures exist;
- required values were changed;
- the program ran successfully;
- expected output behaviour occurred;
- the learner used the current concept;
- required lines were not bypassed or deleted;
- no untaught workaround was necessary.

Do not make checking unnecessarily strict.

Accept different valid learner choices when the task allows them.

For personalised activities, do not require one specific name, city,
food, message, or other personal value.

Feedback must explain what succeeded or what one next step is needed.

Prefer:

“You changed the variable successfully.”

“Python remembered your new value.”

“Almost there—look at the value after =.”

Avoid:

“Invalid submission.”

“You failed.”

“Wrong answer.”

==================================================
ERRORS AND CONFIDENCE
==================================================

Treat errors as a normal part of programming.

Use calm language such as:

“Python found something we can fix.”

“Nothing is broken. Let’s inspect this line.”

“Check whether the text has quotation marks on both sides.”

When possible, translate browser/Python errors into beginner-friendly
guidance without hiding the real error completely.

Do not provide the complete solution immediately.

Use progressive help:

1. gentle hint;
2. more specific hint;
3. show one step;
4. full solution only when requested.

Celebrate the exact thing the learner achieved.

Do not use empty praise after every click.

==================================================
PROGRESS AND COMPLETION
==================================================

Practice progress should be encouraging, not competitive.

The learner may see information such as:

- practices completed;
- different variations tried;
- predictions tested;
- errors explored and fixed.

Opening or loading a practice must not count as completing it.

A practice should count only after meaningful interaction, such as:

- changing or completing code;
- running it;
- satisfying the activity’s checking rules.

Store appropriate progress in browser storage under the established
course progress model.

Do not store unnecessary personal code or personal information.

Practice Coach participation should support learning without creating
pressure.

Follow the lesson completion rules defined by the course architecture.
Do not silently weaken or replace them.

==================================================
SHARED ARCHITECTURE
==================================================

Implement Practice Coach once in the shared lesson engine.

Do not create separate HTML pages for activities.
Do not duplicate the lesson engine.
Do not hard-code the complete feature only for this lesson.

The lesson data may provide an optional structure similar to:

practiceCoach: {
  knowledgeBoundary: {
    current: [...],
    previous: [...],
    prohibited: [...]
  },
  activities: [...]
}

The exact schema may be improved if the repository already has a more
suitable established pattern.

Lessons without Practice Coach data must continue rendering normally.

If an activity only requires new structured lesson data, do not modify
shared HTML, CSS, or JavaScript unnecessarily.

Any shared-engine improvement must benefit future lessons and preserve
existing lessons.

==================================================
DESIGN REQUIREMENTS
==================================================

Preserve the existing Python · DeTLeng visual identity:

- bright premium learning environment;
- ivory and white surfaces;
- deep emerald typography;
- Python-inspired yellow;
- cyan interaction states;
- coral challenge areas;
- violet learning and quiz areas;
- strong readability;
- desktop and mobile responsiveness;
- DeTLeng/AapKaUstaad ecosystem.

Do not introduce a generic developer theme.
Do not add random frameworks or dependencies.

Keep the primary practice flow visually clear:

Try This Practice
→ Run Python
→ Check My Work
→ Give Me Another

Keep hints, additional help, and solutions secondary until needed.

Regularly check mobile layouts, long code, long feedback, and button
wrapping.

==================================================
QUALITY AND VERIFICATION
==================================================

Before completing this lesson’s Practice Coach:

1. Read the full current lesson.
2. Read the previous lesson.
3. Confirm exactly what the learner already knows.
4. Identify the current lesson’s central learning behaviour.
5. Define the prohibited future-knowledge boundary.
6. Create one activity fully before creating the next.
7. Run every starter program.
8. Verify every expected output.
9. Test every accepted solution.
10. Verify checking rules against correct solutions.
11. Verify checking rules against realistic incorrect attempts.
12. Verify hints do not reveal too much too quickly.
13. Confirm generated variations remain valid.
14. Test “Try This Practice”.
15. Test Reset Code for the current activity.
16. Test Write Your Own Code.
17. Test Run Python.
18. Test Check My Work.
19. Test Give Me Another Practice.
20. Test progress persistence.
21. Test the current lesson on desktop and mobile.
22. Test representative previous lessons for regression.
23. Confirm lessons without Practice Coach data still work.
24. Review the diff.
25. Remove dead code and accidental duplication.

All Python behaviour must be technically correct.

Do not fake browser execution for unsupported Python features.
If the browser runtime creates a limitation, explain it honestly.

==================================================
REPOSITORY WORKFLOW
==================================================

Work on this lesson only.

Before editing, inspect the latest repository state.

After completing and verifying the Practice Coach work:

- save changes into the correct shared engine and lesson-data files;
- review the diff;
- test the current and representative previous lessons;
- commit with a clear message;
- push to the GitHub repository;
- verify that the remote repository contains the commit;
- stop.

Do not begin the next lesson automatically.

If this task materially changes the curriculum, design identity,
shared architecture, public URLs, privacy model, paid API usage,
or browser-only philosophy, stop before implementing that decision
and ask for permission.

==================================================
FINAL SELF-REVIEW
==================================================

Before declaring the work complete, ask:

Teacher:
“Does each activity make the current concept easier to understand?”

Engineer:
“Is the capability implemented once in the shared engine and supplied
through structured lesson data?”

Curriculum guardian:
“Does every activity stay inside current and previous knowledge?”

Learner:
“Would a nervous beginner feel safe trying again?”

If any answer is no, improve the work before committing.

==================================================
SHORT COMPLETION REPORT
==================================================

Use this format:

Practice Coach completed: [LESSON NUMBER] — [LESSON TITLE]
Activities added: [NUMBER]
Starter programs tested: Yes/No
Solutions verified: Yes/No
Checking rules verified: Yes/No
Knowledge boundary verified: Yes/No
Mobile/desktop tested: Yes/No
Previous lessons checked: Yes/No
Repository updated: Yes/No
Commit pushed: [COMMIT/LINK]
Shared engine changed: Yes/No — [SHORT REASON]

Next lesson ready:
[NUMBER] — [TITLE]

Waiting for your permission to continue.
Type: ok
