# Degree Classification Calculator

A single-page web app that helps Solent University undergraduates work out where their degree classification is heading, from their Level 5 and Level 6 module marks.

Students type in their module marks as they get them. The page picks out the modules that count, works out the classification mark the same way the university does, and shows the class it gives. If some marks aren't back yet, it shows a projected class and the average they'd need in the remaining modules for a 1st, 2:1, 2:2 or 3rd.

The whole app is one file, [`index.html`](index.html), written in plain HTML, CSS and JavaScript. There's no build step and no server. It's a companion to the [Module Grade Calculator](https://martinsolent.github.io/Module-average-grade-calculator/) and uses the same look and the same save/load approach.

**Is it accurate?** Yes. The calculator was tested against the university's own spreadsheet on 1,502 sets of marks and matched every one. See the full [verification report](verification.html).

> **A rough guide, not the official calculation.** This calculator gives students a rough idea of where their degree is heading. They should also use the university's official degree calculation spreadsheets to check their results. Only the exam board decides a student's final classification, and all marks are provisional until it has confirmed them.

## Video walkthrough

A narrated walkthrough (2 minutes 26 seconds) plays near the top of the app page, just under the disclaimer. It goes through setting credits, typing marks, leaving marks still to come blank, the projected class and what's needed, working out a mark from assessment grades, the final classification, saving the JSON file and the top-up option. The disclaimer opens and closes the video and runs along the bottom throughout. You can also [download the MP4](outputs/degree-classification-calculator-walkthrough.mp4) to use elsewhere, for example in Moodle or a lecture.

## Background

Working out a degree classification at Solent isn't a simple average. Only the second and third years (Levels 5 and 6) count, and the classification mark is built from two parts: the best 100 credits at Level 6, and the best 100 credits left over from both years. Which modules land in which part depends on every other mark, so students only get a clear picture once most of their marks are in. The university's own guidance describes this as working backwards.

The university gives students several things to help:

- the Academic Regulations, where section 25 sets out the method
- a slide deck and narrated video explaining the method with a worked example
- the Standard Undergraduate Degree Calculator, an Excel spreadsheet, with a video showing how to fill it in

The spreadsheet works, but it asks a lot of students. They have to put their lowest 20 credit Level 6 module in a particular yellow cell, and if they put it somewhere else the result is wrong. Blank marks count as zero, so a half-filled sheet shows a misleadingly low class. It can't take a 40 credit module at Level 5 (students are sent to separate versions), and it doesn't cover top-up degrees.

This calculator applies the same rules but takes the sorting and setting up away from the student.

## How the classification is worked out

This follows section 25 of the Academic Regulations.

**Standard degree (Levels 5 and 6)**

```
classification mark = 0.7 × (average of best 100 credits at Level 6)
                    + 0.3 × (average of best 100 credits from what's left at Levels 5 and 6)
```

- Only whole modules count, and each average is weighted by credits, so a 40 credit module counts twice as much as a 20 credit one.
- Every Level 6 includes a 40 credit final project (a double module), so students usually take five modules in their final year. With the usual pattern (six 20 credit modules at Level 5; the project plus four 20 credit modules at Level 6), the weakest 20 credit Level 6 module drops into the 30% group, and the two weakest marks of everything left over aren't used at all.
- Averages are worked out to two decimal places.
- Level 4 doesn't count. Like the university spreadsheet, the calculator assumes all Level 4 modules have been passed.

**Top-up degree (Level 6 only)**

The classification mark is the average of the best 100 credits at Level 6 (section 25.1). Section 23.5 uses the same method for students with fewer than 60 Level 5 credits studied at Solent, for example after direct entry to Level 6.

**Class boundaries (section 25.3)**

| Classification mark | Class |
|---|---|
| 69.50 or more | First Class (1st) |
| 59.50 to 69.49 | Upper Second (2:1) |
| 49.50 to 59.49 | Lower Second (2:2) |
| 39.50 to 49.49 | Third Class (3rd) |

**Module marks from assessments.** Each assessment grade is multiplied by its weighting, the results are added up, and the total is rounded to a whole number (section 17.6), as in the university spreadsheet.

## What it does

- **Video walkthrough** near the top of the page.
- **Simple mark entry.** Level 5 starts with six 20 credit rows. Level 6 starts with the final project, fixed at 40 credits and always included, plus four 20 credit rows. Students type a mark into each row; a module name is optional. If another module has a different credit value it can be changed with one click, and rows can be added or removed.
- **No sorting.** Marks can go in any order. The calculator checks every combination of whole modules and picks the best 100 credits itself, so there's no yellow box to get right.
- **Credit check.** A running total for each year turns green at 120 credits. Nothing is calculated until both years add up.
- **Marks still to come.** Empty marks count as pending, not zero. The results show a projected class, assuming the student keeps their current average, and a table of the average they'd need in the remaining credits for each class.
- **Where each module counts.** A table tags every module as *70% group*, *30% group* or *Not counted*, and a scale shows where the mark sits against the class boundaries.
- **Mark from assessments.** The **%** button on a row opens a small helper for up to four assessments. The module mark it works out goes straight into the row.
- **Top-up option** for Level 6 only students.
- **The rules on the page,** with a button that loads the worked example from the university slides (71.00, First).
- **Downloads.** JSON (to carry on later), PDF and spreadsheet (.xlsx).
- **Carry on later.** **Load saved results (.json)** brings back every mark from a saved file.
- **Checks as you type.** Marks must be between 0 and 100; problems are shown in red.
- **Light and dark themes,** and **Clear / Start again**.

## Accuracy

The calculator was checked against every document the university provides: the regulations, the slides, both videos and the spreadsheet.

- The university spreadsheet was run in LibreOffice and filled in by script with 1,502 sets of marks, all using the standard pattern (six 20 credit modules at Level 5; the 40 credit dissertation plus four 20 credit modules at Level 6) and including the worked examples from both videos. The calculator matched it every time, on the Level 6 average, the remaining-credits average, the overall mark and the class.
- A further 600 sets of marks used course shapes the spreadsheet can't take (40 credit modules at Level 5) and the top-up method. These were checked against a separate implementation written straight from the regulations, and all 600 matched.

The [verification report](verification.html) has the details, including the cases where the spreadsheet gives a different answer because it's been filled in wrongly.

## Using it through the year

1. Open the page and check the credits for each year. The Level 6 final project is already set at 40 credits, and the other modules at 20. Each year should show 120.
2. Type in the marks you have. Leave the rest empty.
3. Click **JSON** under the results and keep the file somewhere safe, such as OneDrive.
4. When more results come out, open the page, click **Load saved results (.json)**, add the new marks and save a new JSON file.

The site doesn't keep a copy of anything. If the JSON file is lost, the marks have to be typed in again.

## Limits

- It's a guide only. It doesn't apply compensation, resits, deferrals or exam board decisions.
- If a student's modules can't make exactly 100 credits from whole modules, the regulations don't say what happens. The calculator uses the nearest larger set and tells the student to check with the Student Achievement Team.
- Integrated master's and foundation degrees aren't covered.

For help with their classification, students can contact the Student Achievement Team at student.achievement@solent.ac.uk.

## Running it

Open `index.html` in a browser, or host it with GitHub Pages; nothing needs setting up beyond turning Pages on for the repository.

The calculations, JSON download and file loading all work offline. The PDF and spreadsheet buttons load [jsPDF](https://github.com/parallax/jsPDF) and [SheetJS](https://sheetjs.com/) from a CDN the first time they're clicked, so they need an internet connection.

## Files

- `index.html`: the whole app (layout, styling and logic)
- `outputs/degree-classification-calculator-walkthrough.mp4`: the narrated walkthrough video shown on the page
- `outputs/walkthrough-poster.jpg`: the still shown on the video before it plays
- `verification.html`: the verification report
- `README.md`: this file
