# Census — Weekly Project

Overview
--------
This project (Census) is the weekly practice assignment for the Mobile Applications Development class. It is a small Android application written in Kotlin that manages person records (create, read, update, delete). The project focuses on working with layouts, standard controls (EditText, ImageButton, DatePicker), and a simple in-memory data management layer.

Week objectives
---------------
- Design a data entry form for persons using Android layouts.
- Handle button events and show a DatePicker to select the birth date.
- Implement a controller and an in-memory data manager for basic CRUD operations.
- Learn to separate responsibilities (UI, controller, data, utilities).

Main features
-------------
- Add a new person.
- Search by ID and populate the form with data.
- Edit and update an existing record.
- Delete a record.
- Date picker for the birth date selection.

Project structure (summary)
---------------------------
- app/
  - src/main/java/
    - cr/ac/utn/census/ (main activity: `PersonActivity.kt`)
    - Controller/ (`PersonController.kt`)
    - Entity/ (`Person.kt`, `Province.kt`)
    - Data/ (in-memory manager `MemoryDataManager`)
    - Util/ (`Util.kt`)
  - src/main/res/layout/
    - `activity_person.xml` (main form layout)

Important files
----------------
- `app/src/main/res/layout/activity_person.xml` — The form layout. Contains a `TableLayout` with several `TableRow` elements hosting `TextView`, `EditText` and `ImageButton` controls.
- `app/src/main/java/cr/ac/utn/census/PersonActivity.kt` — UI logic and DatePicker handling.
- `app/src/main/java/Entity/Person.kt` — Data model for `Person`.
- `app/src/main/java/Controller/PersonController.kt` — Business logic wrapper for the data manager.
- `app/src/main/java/Util/Util.kt` — Utility helpers (date parsing, dialogs, navigation).

Requirements
------------
- Android Studio (recommended) with Kotlin support.
- Android SDK configured (minimum SDK is defined in the project's `build.gradle`).
- Java 11 or newer (depending on project configuration).
- OS: Windows, macOS or Linux.

Quick start — open and run
-------------------------
1. Open the `Census` project folder in Android Studio.
2. Let Gradle sync dependencies.
3. Connect an emulator or device and run the app.

Quick commands (Windows — cmd.exe)
```
cd D:\aplicaciones_moviles\week6-Caleb\weekly-project-g1\Census
gradlew assembleDebug
gradlew installDebug
```

Notes about the layout and aligning the date button
--------------------------------------------------
- In `activity_person.xml` the birthdate row (`TextView` + `ImageButton`) is built using a `TableRow`. If the calendar button is not aligned as expected, check these points (without changing components):
  - The preceding `TextView` should not use `layout_width="match_parent"` because it will take the full width and push other elements. Use `wrap_content` or `0dp` with `layout_weight` when you need to control spacing.
  - For RTL support prefer `android:layout_marginStart` / `android:layout_marginEnd` instead of `marginLeft` / `marginRight`.
  - Useful attributes to position the `ImageButton` inside a `TableRow`:
    - `android:layout_gravity="center_vertical|end"` or `start` depending on the desired side.
    - `android:layout_marginStart="16dp"` / `android:layout_marginEnd="16dp"` for spacing.
  - To move the button left from its current position, increase `android:layout_marginStart` on the button or ensure the previous `TextView` is not occupying the whole width.

Best practices and suggested next steps
-------------------------------------
- Avoid nesting `TableRow` inside another `TableRow` (this causes alignment problems). If you need complex cell contents, use a child `LinearLayout` inside the `TableRow` cell or split rows appropriately.
- For more flexible layouts consider using `ConstraintLayout` or `LinearLayout` with weights instead of `TableLayout` for complex arrangements.
- Add validations and unit tests for `PersonController`.

Accessibility & improvements
---------------------------
- Add `android:contentDescription` to image buttons for accessibility.
- Provide `android:hint` or `android:labelFor` for `EditText` fields and consider `android:autofillHints` to improve autofill behaviour.

Instructor notes / contact
-------------------------
- This README is a quick guide for the weekly submission.
- If you want, I can add a short step-by-step guide with 2–3 concrete solutions to fix the date button alignment in `activity_person.xml` without changing the set of components. Tell me which approach you prefer and I will apply it.

License
-------
Educational project — for learning purposes only.
