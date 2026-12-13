# MOP 3231 Machine Learning (Python) — Practice final exam, Variant 1 (not graded)

A sample variant of the final exam of *Machine Learning (Python)*, MOP 3231, Narxoz University, fall semester
2026-2027, for you to practise on. It has the format of the real exam: a **combined** paper with a practical part on a
computer (Tasks 1–3, 60 points) and written theoretical questions (Tasks 4–7, 40 points), **120 minutes** in total,
no oral defence. The real exam has the same format, rules and marking, but different tasks.

**Nothing here is submitted or graded, and no solutions are published.** Mark your own work with the rubric on the
last pages of the PDF paper, and bring your questions to the Week 15 consultations.

## What is here

| File | What it is |
|---|---|
| `MOP3231_Practice_Final_Exam_Variant1.pdf` | The paper: tasks, time, rules, procedure and the rubric for marking your own work |
| `practice_variant1.ipynb` | The notebook you work in: the text of Tasks 1–7, an empty code cell and a conclusion cell for each practical task, and an answer cell for each theoretical question |
| `requirements.txt` | Pinned library versions the paper is written and checked against |
| `check_environment.py` | Checks the installed libraries and that the three data sets load without internet |
| `.gitignore` | Keeps the virtual environment and notebook checkpoints out of git |

There are no data files. The three data sets (`load_diabetes`, `load_breast_cancer`, `load_wine`) are built into
scikit-learn and work offline.

## Setup

You need **Python 3.11, 3.12, 3.13 or 3.14** (check with `python3 --version`; on Windows `python --version`).

```bash
python3 -m venv .venv
source .venv/bin/activate        # Windows PowerShell: .venv\Scripts\Activate.ps1
pip install -r requirements.txt
pip install notebook             # Jupyter is not part of requirements.txt
python check_environment.py
```

On Windows, create the environment with `py -m venv .venv` (or `python -m venv .venv`) instead of `python3 -m venv .venv`.

`check_environment.py` prints the library versions and loads the three data sets. It ends with `Environment OK.` when
everything works. Then start Jupyter with `jupyter notebook` and open `practice_variant1.ipynb`.

## How to practise

1. Read the PDF paper once, then start a **120-minute timer**. About 90 minutes for Part 1 (Tasks 1–3) and 30 minutes
   for Part 2 (Tasks 4–7) are suggested; you may split the time as you like.
2. Work only in the notebook: code and a short conclusion for each practical task, and written answers in the
   markdown cells for the theoretical questions.
3. Work as you would on the exam day: no internet and no AI assistants, only the libraries and their built-in
   documentation (`help()`, docstrings).
4. When the time is up, mark yourself with the rubric on the last pages of the PDF. The numbers in the rubric are
   approximate expected results to check your own against.
5. Optional: rehearse the submission by pushing the notebook to your own GitHub repository. On the exam day you submit
   the URL of the final commit. Nothing is submitted for this practice variant.

## On the exam day

- You work on a university computer with Jupyter and the libraries already installed.
- Internet access is prohibited, except GitHub, which is used only to push the notebook at the end of the exam.
  AI assistants, messengers, personal notes and external files are prohibited.
- You push the notebook to your GitHub repository and submit the URL of the final commit. The notebook must run from
  top to bottom without errors. Only the notebook at the final commit is graded.
- The exam score (max. 100) counts 40% of the overall course grade.
