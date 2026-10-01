Build a simple Kotlin Android APK application using IntelliJ IDEA.

The application is a SCORE COMPUTATION application.

IMPORTANT:
- The app must open directly on the Computation screen.
- There are 4 selections/modules in total.
- Only the first selection, Computation, is functional.
- The other 3 selections are placeholders for future tasks.
- Do NOT implement functionality for the other 3 selections yet.
- Keep the application simple, clean, and easy to modify later.

==================================================
MAIN NAVIGATION
==================================================

Create 4 selectable sections:

1. COMPUTATION
2. PLACEHOLDER 2
3. PLACEHOLDER 3
4. PLACEHOLDER 4

When the application starts:

COMPUTATION must automatically be selected.

When the user selects Placeholder 2, 3, or 4, simply display:

"Coming Soon"

Do not create any additional functionality for these sections.

==================================================
COMPUTATION SCREEN
==================================================

The main functional screen is a score calculator.

Create the following input fields:

Score
[ numeric input ]

Total Score
[ numeric input ]

Then create a button:

[ CALC ]

Below the button, display the calculation results:

Score
[entered score]

Total Score
[entered total score]

Final Score
[calculated result]

Pass or Fail
[PASS / FAIL]

==================================================
GRADING FORMULA
==================================================

IMPORTANT:

Do NOT calculate the result using:

Score / Total Score × 100

Instead, use this exact formula:

Final Score = (Score / Total Score × 50) + 50

Example:

Score = 80
Total Score = 100

Final Score:
(80 / 100 × 50) + 50
= 40 + 50
= 90

Therefore:

Score: 80
Total Score: 100
Final Score: 90
Pass or Fail: PASS

Another example:

Score = 50
Total Score = 100

Final Score:
(50 / 100 × 50) + 50
= 25 + 50
= 75

Result:
PASS

==================================================
PASS / FAIL
==================================================

Use a passing score of 75.

Create a configurable constant:

PASSING_SCORE = 75.0

Logic:

If Final Score >= PASSING_SCORE:
    PASS

If Final Score < PASSING_SCORE:
    FAIL

Do not hard-code the value 75 in multiple places.

==================================================
INPUT VALIDATION
==================================================

Handle the following cases properly:

- Score is empty
- Total Score is empty
- Score is not numeric
- Total Score is not numeric
- Total Score is 0
- Score is greater than Total Score
- Negative values

Display a clear error message instead of allowing the application to crash.

==================================================
UI DESIGN
==================================================

Create a simple Android mobile interface inspired by a basic score-computation form.

The interface should have:

- A clear application title
- Navigation/selection area for the 4 sections
- Computation selected by default
- Clearly labeled input fields
- Numeric keyboard for score inputs
- A visible CALC button
- A clearly separated result section
- Large, readable result values
- Clean spacing
- Simple and professional appearance
- Mobile-friendly layout

Do NOT recreate the old desktop VBA UserForm literally.

Adapt the concept into a proper Android mobile application.

==================================================
DATABASE PREPARATION
==================================================

The application will eventually use SQLite.

Prepare the project so SQLite can be added easily.

Eventually, computation records should be able to contain:

- Score
- Total Score
- Final Score
- Pass/Fail
- Date/Time
- Notes

For this first version, do not build a complicated database system.

The immediate priority is getting the computation working.

==================================================
CODE STRUCTURE
==================================================

Use Kotlin.

Keep the computation logic separate from the UI logic.

For example:

MainActivity.kt
ComputationCalculator.kt
DatabaseHelper.kt

You may use another reasonable structure if it is simpler.

Avoid unnecessary libraries and unnecessary architecture.

The application must compile and run successfully.

==================================================
FINAL REQUIRED FLOW
==================================================

The finished first version must work like this:

OPEN APK
↓
COMPUTATION IS AUTOMATICALLY SELECTED
↓
ENTER SCORE
↓
ENTER TOTAL SCORE
↓
PRESS CALC
↓
CALCULATE:

(Score / Total Score × 50) + 50

↓
DISPLAY SCORE
↓
DISPLAY TOTAL SCORE
↓
DISPLAY FINAL SCORE
↓
COMPARE FINAL SCORE WITH 75
↓
DISPLAY PASS OR FAIL

Example:

Input:

Score: 80
Total Score: 100

Output:

Score: 80
Total Score: 100
Final Score: 90
Pass or Fail: PASS

The other three selections must remain placeholders only.