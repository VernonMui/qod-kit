# QOD File Map and Decisions Log (v7) (read this first)

## What the QOD System Package is

The **QOD System Package** is the whole kit. It has four parts:

1. **The routine and the sheet:** the three components (Individual response, Synthesis, Structured peer interaction) and the paper observation sheet (instrument v4).
2. **The data entry:** the Airtable ([`qod_airtable_build_guide_v8.md`](../1-Enter-Data-in-Airtable/qod_airtable_build_guide_v8.md)) and the entry rules ([`qod_report_design_spec_v15.md`](../1-Enter-Data-in-Airtable/qod_report_design_spec_v15.md), section 3).
3. **The report engine:** the script ([`generate_qod_report_v9.py`](https://github.com/VernonMui/qod-kit/blob/main/2-Export-Data-and-Run/generate_qod_report_v9.py)), the exported CSV, and the Output Package.
4. **The rules and writing:** the reference guide, the question rules, the how-to guides, and the thesis drafts.

The **Output Package** is only the folder the script writes for one run, named after the CSV.

## Folder map (in the order of the work)

```
qod-kit/
  0-Start-Here/                                 (read these first)
    README_QOD_File_Map_v7.md
    QOD_Step_By_Step_v5.md
    qod_issue_guide_v1.md
  1-Enter-Data-in-Airtable/                     (step 1: build Airtable, learn the entry rules)
    qod_airtable_build_guide_v8.md
    qod_report_design_spec_v15.md
  2-Export-Data-and-Run/                        (steps 2 and 3: save the export, run the script)
    generate_qod_report_v9.py
    QOD_S4_Airtable.csv                         (latest export, corrected)
    QOD_Entry_Change_Log_v1.md                  (what was corrected, and why)
  3-Results/                                    (step 4: open and read the results)
    QOD_Output_Package_v9_QOD_S4_Airtable/      (made by the script; move each new one here)
      00_START_HERE_v9.html
      1_Results_and_Visuals/                    (pick what you need)
      2_How_To_Guides/
      3_Backend_and_Checks/                     (good to have; has student codes)
  4-How-To-Guides/                              (for you: beginner guides for the analysis and the writing)
    qod_how_to_analyze_class_sheet_v1.md
    qod_how_to_interpret_abc_lens_v1.md
    qod_how_to_write_discussion_v1.md
    qod_how_to_count_by_hand_v3.md
  Project-Knowledge/                            (for AI: rules and background)
    qod_working_reference_guide_v13.md
    QOD_Project_Instructions_v3.md
    qod_report_questions_scenarios_v5.md
  Thesis/                                       (researcher only)
    Introduction/qod_introduction_draft_v1.md
    Methodology/QOD_Methodology_Chapter_v2.md
    References/QOD_References_v1.md
    Appendices/QOD_Appendices_v2.md
    Analysis/QOD_Analysis_Chapter_APA_v1.md (and .docx)
    Results/QOD_Results_Chapter_APA_v1.md (and .docx)
    Results_Combined/QOD_Results_Combined_APA_v2.md (and .docx)
    Discussion/qod_discussion_draft_v5.md
```

**The workflow, in four steps.** (1) Enter your observations in Airtable using the entry rules (folder 1). (2) Export the table as a CSV and save it next to the script (folder 2). (3) Run the script (folder 2). The script writes its package next to itself, in folder 2; move that package into folder 3. (4) Open [`00_START_HERE_v9.html`](../3-Results/QOD_Output_Package_v9_QOD_S4_Airtable/00_START_HERE_v9.html) in the package (folder 3). The beginner guides for analysis and writing are in [`4-How-To-Guides`](https://github.com/VernonMui/qod-kit/tree/main/4-How-To-Guides). [`Project-Knowledge`](https://github.com/VernonMui/qod-kit/tree/main/Project-Knowledge) and [`Thesis`](https://github.com/VernonMui/qod-kit/tree/main/Thesis) are for the researcher.

## Every file: purpose, how it helps, where it serves

| File | Purpose | How it helps | Where it serves |
|---|---|---|---|
| [`README_QOD_File_Map_v7.md`](README_QOD_File_Map_v7.md) | Map and decisions log | Tells you which file is current and what each is for | [`0-Start-Here/`](https://github.com/VernonMui/qod-kit/tree/main/0-Start-Here) |
| [`QOD_Step_By_Step_v5.md`](QOD_Step_By_Step_v5.md) | Instructions from Airtable to results and visuals, for a first-time reader | Removes guessing at each step; separates files you pick from files that are only good to have | [`0-Start-Here/`](https://github.com/VernonMui/qod-kit/tree/main/0-Start-Here) |
| [`qod_issue_guide_v1.md`](qod_issue_guide_v1.md) | Classroom issues QOD can help a teacher notice, each in plain, advertisement, and academic wording | Helps you explain QOD to different readers; includes a teacher handout | [`0-Start-Here/`](https://github.com/VernonMui/qod-kit/tree/main/0-Start-Here) |
| [`qod_airtable_build_guide_v8.md`](../1-Enter-Data-in-Airtable/qod_airtable_build_guide_v8.md) | Builds the Airtable, the Entry check formula, optional automations | Field names, formulas, and a test set whose counts were checked with the script | [`1-Enter-Data-in-Airtable/`](https://github.com/VernonMui/qod-kit/tree/main/1-Enter-Data-in-Airtable) |
| [`qod_report_design_spec_v15.md`](../1-Enter-Data-in-Airtable/qod_report_design_spec_v15.md) | The report and data rules, including the six entry rules | Lets anyone rebuild the Airtable and report the same way | [`1-Enter-Data-in-Airtable/`](https://github.com/VernonMui/qod-kit/tree/main/1-Enter-Data-in-Airtable) |
| [`generate_qod_report_v9.py`](https://github.com/VernonMui/qod-kit/blob/main/2-Export-Data-and-Run/generate_qod_report_v9.py) | The report script | Turns the CSV into the whole output package with one click | [`2-Export-Data-and-Run/`](https://github.com/VernonMui/qod-kit/tree/main/2-Export-Data-and-Run) |
| [`QOD_S4_Airtable.csv`](https://github.com/VernonMui/qod-kit/blob/main/2-Export-Data-and-Run/QOD_S4_Airtable.csv) | Your latest data export (corrected) | The only input to the script | [`2-Export-Data-and-Run/`](https://github.com/VernonMui/qod-kit/tree/main/2-Export-Data-and-Run) |
| [`QOD_Entry_Change_Log_v1.md`](../2-Export-Data-and-Run/QOD_Entry_Change_Log_v1.md) | The 14 rows that differ from what was first recorded, with old and new values and the reason for each | Lets a write-up say how many entries were corrected and why | [`2-Export-Data-and-Run/`](https://github.com/VernonMui/qod-kit/tree/main/2-Export-Data-and-Run) |
| [`QOD_Output_Package_v9_<csv name>/`](https://github.com/VernonMui/qod-kit/tree/main/3-Results/QOD_Output_Package_v9_QOD_S4_Airtable) | Everything one run makes, in three groups | One organized folder per export, never overwritten | [`3-Results/`](https://github.com/VernonMui/qod-kit/tree/main/3-Results) (the script writes it in [`2-Export-Data-and-Run/`](https://github.com/VernonMui/qod-kit/tree/main/2-Export-Data-and-Run); move it) |
| [`qod_working_reference_guide_v13.md`](../Project-Knowledge/qod_working_reference_guide_v13.md) | Rules, decisions, writing principles, talking rules, repository rules, folder structure, and the file list for a new chat | Brings a new chat or reader up to date | [`Project-Knowledge/`](https://github.com/VernonMui/qod-kit/tree/main/Project-Knowledge) (researcher only) |
| [`QOD_Project_Instructions_v3.md`](../Project-Knowledge/QOD_Project_Instructions_v3.md) | Short rules to paste into the Claude Project's Instructions field | Makes every chat in the project start with the talking and repository rules | [`Project-Knowledge/`](https://github.com/VernonMui/qod-kit/tree/main/Project-Knowledge) |
| [`qod_report_questions_scenarios_v5.md`](../Project-Knowledge/qod_report_questions_scenarios_v5.md) | Rules for the report's questions | Shows what triggers each question and what is built | [`Project-Knowledge/`](https://github.com/VernonMui/qod-kit/tree/main/Project-Knowledge) |
| [`qod_how_to_count_by_hand_v3.md`](../4-How-To-Guides/qod_how_to_count_by_hand_v3.md) | By-hand counting | Checks the script's counts on a sample. Covers sections 1 to 6 only | [`4-How-To-Guides/`](https://github.com/VernonMui/qod-kit/tree/main/4-How-To-Guides) |
| [`qod_how_to_analyze_class_sheet_v1.md`](../4-How-To-Guides/qod_how_to_analyze_class_sheet_v1.md) | How to read the one-page class sheet and write about it | A worked example, panel by panel | [`4-How-To-Guides/`](https://github.com/VernonMui/qod-kit/tree/main/4-How-To-Guides) |
| [`qod_how_to_interpret_abc_lens_v1.md`](../4-How-To-Guides/qod_how_to_interpret_abc_lens_v1.md) | The A-B-C lens for interpretation | Turns a number into what students may have needed and what a teacher could do | [`4-How-To-Guides/`](https://github.com/VernonMui/qod-kit/tree/main/4-How-To-Guides) |
| [`qod_how_to_write_discussion_v1.md`](../4-How-To-Guides/qod_how_to_write_discussion_v1.md) | How to write a Discussion section | Explains question, method, answer, and how to connect each finding to the literature | [`4-How-To-Guides/`](https://github.com/VernonMui/qod-kit/tree/main/4-How-To-Guides) |
| [`qod_evolution_v1.md`](../Project-Knowledge/qod_evolution_v1.md) | How QOD changed from October to December, with the turning points and noteworthy moments | Shows how the study developed, and where each idea could go in the thesis | [`Project-Knowledge/`](https://github.com/VernonMui/qod-kit/tree/main/Project-Knowledge) |
| [`qod_introduction_draft_v1.md`](../Thesis/Introduction/qod_introduction_draft_v1.md) | Introduction chapter | The Introduction text | [`Thesis/Introduction/`](https://github.com/VernonMui/qod-kit/tree/main/Thesis/Introduction) |
| [`QOD_Methodology_Chapter_v2.md`](../Thesis/Methodology/QOD_Methodology_Chapter_v2.md) | Methodology chapter | The Methodology text. Consent details are in the thesis | [`Thesis/Methodology/`](https://github.com/VernonMui/qod-kit/tree/main/Thesis/Methodology) |
| [`QOD_References_v1.md`](../Thesis/References/QOD_References_v1.md) | Reference list for the whole thesis | Every source cited in the chapters, in APA style | [`Thesis/References/`](https://github.com/VernonMui/qod-kit/tree/main/Thesis/References) |
| [`QOD_Appendices_v2.md`](../Thesis/Appendices/QOD_Appendices_v2.md) | Appendices A to N | What each appendix shows. Some pictures are kept in the thesis | [`Thesis/Appendices/`](https://github.com/VernonMui/qod-kit/tree/main/Thesis/Appendices) |
| [`QOD_Analysis_Chapter_APA_v1.md`](../Thesis/Analysis/QOD_Analysis_Chapter_APA_v1.md) | Separate version, part 2: the analysis only, with a Word version | Compares the components, sessions, and students, with APA tables and figures | [`Thesis/Analysis/`](https://github.com/VernonMui/qod-kit/tree/main/Thesis/Analysis) |
| [`QOD_Results_Combined_APA_v2.md`](../Thesis/Results_Combined/QOD_Results_Combined_APA_v2.md) | The Results chapter: results and analysis together, with a Word version | Classroom examples and color graphs in one place | [`Thesis/Results_Combined/`](https://github.com/VernonMui/qod-kit/tree/main/Thesis/Results_Combined) |
| [`QOD_Results_Chapter_APA_v1.md`](../Thesis/Results/QOD_Results_Chapter_APA_v1.md) | Separate version, part 1: the results only, with a Word version | What was found, with APA tables and figures | [`Thesis/Results/`](https://github.com/VernonMui/qod-kit/tree/main/Thesis/Results) |
| [`qod_discussion_draft_v5.md`](../Thesis/Discussion/qod_discussion_draft_v5.md) | Interpretation | The Discussion text | [`Thesis/Discussion/`](https://github.com/VernonMui/qod-kit/tree/main/Thesis/Discussion) |

**Inside the Output Package.** Group A, results and visuals ([`1_Results_and_Visuals`](https://github.com/VernonMui/qod-kit/tree/main/3-Results/QOD_Output_Package_v9_QOD_S4_Airtable/1_Results_and_Visuals)): the Teacher Report (`.md` and `.html`), the One-Page Class Sheet, the Student View (one card for each student), and the Question Explorer. Group B, how-to guides ([`2_How_To_Guides`](https://github.com/VernonMui/qod-kit/tree/main/3-Results/QOD_Output_Package_v9_QOD_S4_Airtable/2_How_To_Guides)): the Analysis Guide and the Classroom Use Guide. Group C, backend and checks ([`3_Backend_and_Checks`](https://github.com/VernonMui/qod-kit/tree/main/3-Results/QOD_Output_Package_v9_QOD_S4_Airtable/3_Backend_and_Checks)): the Data Sheet and the Data Checks. The Start Here page gives the purpose, use, and home of each.

## What to give a new AI chat

* **Always:** [`qod_working_reference_guide_v13.md`](../Project-Knowledge/qod_working_reference_guide_v13.md), [`qod_report_design_spec_v15.md`](../1-Enter-Data-in-Airtable/qod_report_design_spec_v15.md), [`qod_airtable_build_guide_v8.md`](../1-Enter-Data-in-Airtable/qod_airtable_build_guide_v8.md), this README, [`generate_qod_report_v9.py`](https://github.com/VernonMui/qod-kit/blob/main/2-Export-Data-and-Run/generate_qod_report_v9.py), and the latest CSV. The reference guide carries the talking rules (section 14) and the repository rules (section 15).
* **When you run QOD:** [`QOD_Step_By_Step_v5.md`](QOD_Step_By_Step_v5.md).
* **When you work on question wording or check counts by hand:** [`qod_report_questions_scenarios_v5.md`](../Project-Knowledge/qod_report_questions_scenarios_v5.md) and [`qod_how_to_count_by_hand_v3.md`](../4-How-To-Guides/qod_how_to_count_by_hand_v3.md).
* **When you write chapters:** the three drafts in [`Thesis`](https://github.com/VernonMui/qod-kit/tree/main/Thesis), [`QOD_Entry_Change_Log_v1.md`](../2-Export-Data-and-Run/QOD_Entry_Change_Log_v1.md), and the literature review.
* **Not needed:** the Output Package (the script rebuilds it from the CSV).
* **Also:** paste [`QOD_Project_Instructions_v3.md`](../Project-Knowledge/QOD_Project_Instructions_v3.md) into the Project's Instructions field, so the rules apply to every chat without anyone attaching them. The field was empty when last checked.

## Please confirm (these affect the data and the drafts)

1. **Four entries to compare with the paper sheet** (none breaks a rule): S07, Session 3, structured peer interaction (initial performance 0, no difficulty code, no help, no note; the paper note "He taught others." was never entered); S08, Session 1, individual response (initial performance 1, no code, no help); S04, Session 2, structured peer interaction (initial performance 2 with U, no help, no note); and S02, Session 1, structured peer interaction (peer level 2, no function letter). Fill the function letter only if you saw what the help was about.
2. **Reasons for the 11 corrected rows.** [`QOD_Entry_Change_Log_v1.md`](../2-Export-Data-and-Run/QOD_Entry_Change_Log_v1.md) has an "[add]" in the last column of each row. Fill it from the paper sheet, not from memory.
3. **Not Recorded always means NO and NO?** Default: yes (rule 1). If you sometimes missed the first attempt but did see someone help, say so, and I will make the Not Recorded rule a CHECK that does not force NO.
4. **What changed in Session 4?** Answered: the worksheet structure and steps were the same as in Session 3, but the desks had been moved from pairs into groups of four. This was in both classes.
5. **Why were three students not recorded** in structured peer interaction in Session 4? Answered: time ran out.
6. **Two function letters** (S05, Session 1, structured peer interaction, teacher; S06, Session 3, individual response, teacher) were added after the sessions. The Discussion draft has a limitations bullet for this, and the change log has a line for each.
7. **Repository rules:** the guide's section 15 reconciles "update in place" with "version every file" (default: keep the file name in the repository, raise the version inside the file and in the commit message). Tell me if you want version numbers in repository file names.

## Decisions log (to change one, tell me its number)

**1 to 21, summarized** (the numbered wording lived in earlier READMEs that are no longer in this folder): function letters have no limit; "unsupported" is split into no help recorded and support not judged; notes are free-form and are not coded; coverage comes first, with High, Partial, and Low labels; possible ranges before any "higher" or "lower"; help is counted out of opportunities where it could be judged; no generated explanations of cause; percentages only in sentences and only when the total is 20 or more; every updated file gets a new version number; Purpose, Weight, and Risk lines on each section; the wording of the section 7 questions. The remaining numbers are not recoverable and are not repeated here.

22. **Output package:** the script writes one folder with a Start Here page. (Changed in 36.)
23. **Two generated guides** with examples from the user's data: Analysis (8 steps) and Classroom Use (proposals).
24. **Evidence ladder** for each interpreted pattern: Well supported, Supported with caution, Tentative.
25. **Proposals live only in the Classroom Use Guide.** The Teacher Report and the Results chapter do not prescribe.
26. **Newest CSV is used** if the folder holds more than one; its name is printed.
27. **The one-page sheet no longer assumes 27 opportunities per session.**
28. **Packages are named by data file,** so a new export never overwrites an older package.
29. **Data check for Not Recorded** (added after Session 4): initial performance not recorded although both support levels were judged. (Replaced by 34.)
30. **Entry check REVIEW messages:** a blank function at level 1 or higher is REVIEW (compare with paper, not an error).
31. **Export for analysis view** in Airtable is filtered to students with confirmed consent. The script does not read the consent checkbox.
32. **The in-Airtable JavaScript report script was removed** from the build guide (untested, corrupted formatting). The Python script is the report engine.
33. **The entry rules are six numbered rules** (design spec section 3, build guide section 1). A level of NO needs the response NO. Loop is only for support level 0. This replaces v12's "the response may be NO or Loop and the report ignores it."
34. **Initial performance Not Recorded needs both support levels NO and both responses NO.** The Entry check and the script's data checks flag it when either level is not NO, and it is a CHECK, not a REVIEW. This replaces 29.
35. **Optional Airtable automations** apply rules 1 and 4 (Not Recorded makes the support fields NO; a NO level makes its response NO). Not tested inside Airtable. They do not replace the Entry check. The Free plan allows 100 runs a month.
36. **The output package has three groups:** results and visuals, how-to guides, and backend and checks, with a Question Explorer (14 questions, 7 angles, each beside its visual). This replaces 22's layout.
37. **"QOD System Package"** names the whole kit; "Output Package" names one run's folder.
38. **The Teacher Report no longer says "for the thesis."** The weight of section 5 is "High for studying change." People who use QOD may not be writing a thesis.
39. **Talking rules and repository rules** are in the reference guide (sections 14 and 15). The short text for the Project Instructions is in [`QOD_Project_Instructions_v3.md`](../Project-Knowledge/QOD_Project_Instructions_v3.md).
41. **Level 0 and level NO are defined by one question:** "Was I able to see whether this source helped?" Yes and no help is 0; yes and help is 1 or higher; no is NO. A teacher who is also the observer always knows whether they helped, so a difficulty seen, not helped, and not seen to the end is a teacher level of 0. Level 0 counts as judged; level NO counts as not judged. The two are not interchangeable and there is no leeway to use either.
42. **A function letter records what help was about,** so it belongs only where help was given (level 1 or higher). A function letter on a level 0 or level NO row is an error in the Entry check and in the script's checks. The kind of difficulty is recorded in Observable Difficulty.
43. **Four things can go unseen:** the first attempt (Not Recorded), whether a source helped (level NO), what followed seen help (response NO), and what followed a difficulty with no help. The fourth has no field; it is recorded as level 0 and Loop, with a note in Factual Notes if it matters. No new field was added to the instrument.
44. **"No help recorded" means no help was seen,** not that none happened after the observer moved on. The Teacher Report ("How to read this report" and the reading keys for sections 3 and 4), the Question Explorer, the Analysis Guide, and the one-page sheet say so.
45. **The Entry check messages name the rule that was broken,** instead of "CHECK TEACHER ROW."
46. **Entries changed after the first report are logged** (date, row, old value, new value, reason from the paper sheet), so a write-up can say how many were corrected and why.

47. **The corrected export is the data.** 11 of 108 rows were corrected to follow the six entry rules. Teacher level judged is 91 of 108, peer 90, and Session 4 has 3 of 27 opportunities with a NO entry. The Results (v6), Analysis (v3), and Discussion (v5) drafts were rewritten from it. The old export and its package are in `Archive/`.
48. **Statements that changed with the corrected export:** peer support in Session 4 is not shown to be lower than Session 3 (the possible ranges overlap, 3 to 6 and 6); Session 4 was not fully judged (24 of 27); the fall in opportunities with a NO entry did not continue (9, 8, 0, 3 of 27); the 2 difficulty events that counted as "support not judged" now count as "no help recorded" (4 of 54 had no help recorded). Statements about U falling in Session 4, no code predominating in synthesis, and the difficulty not being concentrated in a few students did not change.
49. **The entry change log** ([`QOD_Entry_Change_Log_v1.md`](../2-Export-Data-and-Run/QOD_Entry_Change_Log_v1.md)) lists every entry that differs from what was first recorded, with the reason. The reason from the paper sheet is added by the observer.
50. **Folders follow the order of the work,** with numbers and no spaces in their names so that they work in Git and VS Code: `0_Start_Here`, `1_Airtable_Setup_and_Entry`, `2_Run_It_and_View_Output`, `Project-Knowledge/Design`, `4_Thesis_Chapters`. The design spec moved with the build guide, because the two are used together.
52. **Simpler folders (2026-12-20).** The kit now sits directly in the repository in six folders: [`0-Start-Here`](https://github.com/VernonMui/qod-kit/tree/main/0-Start-Here), [`1-Enter-Data-in-Airtable`](https://github.com/VernonMui/qod-kit/tree/main/1-Enter-Data-in-Airtable), [`2-Export-Data-and-Run`](https://github.com/VernonMui/qod-kit/tree/main/2-Export-Data-and-Run), [`3-Results`](https://github.com/VernonMui/qod-kit/tree/main/3-Results), [`Project-Knowledge`](https://github.com/VernonMui/qod-kit/tree/main/Project-Knowledge) (the rules and background), and [`Thesis`](https://github.com/VernonMui/qod-kit/tree/main/Thesis) (the chapter drafts). Results have their own folder so that the three steps (enter, export and run, read the results) each have one. The script still writes its package next to itself, so each new package is moved from folder 2 to folder 3. File names did not change. This replaces the folder names in 50.

53. **Two corrections on 2026-12-29.** S02, Session 1, structured peer interaction: teacher level NO to 0, because the paper sheet shows no teacher help. S05's class: OakB to OakA. Teacher level judged is now 92 of 108, opportunities with a NO entry are 8, 8, 0, and 3 of 27, and difficulty events by class are OakA 30 and OakB 24. No main pattern changed. These numbers replace the ones in 47 and 48.
54. **Observer notes.** The public CSV and results show every note as written. The script setting `HIDE_NOTE_TEXT` hides the wording of all of them if needed.
55. **The steps of individual response now match the worksheet:** copy the practiced answer, fill in the blank that extends it, and answer the three orange questions (2A to 2C).
56. **Student View (2027-01-01).** The package now includes one card for each student, in order of how often support was recorded, and it marks difficulties that came back after support. It works with any export that follows the build guide. It is for planning and not for grading. The thesis does not rank students. To leave the page out, set `MAKE_STUDENT_VIEW` to `False`.
51. **Everyday words for actions** (for example, "delete", not "clear out") is rule 13 in the reference guide (section 14) and part of rule 1 in the Project Instructions.

## Still to build

* A second observer's agreement report, when you have one.
* Detectors D4 (source contrast), D6 (peer completed the task), and D7 (difficulty without help), and a Templates table in Airtable.
