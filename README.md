# Deadline Rescue

A rule-based academic task prioritizer built in Python for Computational Thinking and Programming (2026CSAE100) at Bennett University. It ranks tasks by urgency so you know what to work on first.

## Features

- Menu-based terminal app to add, view, update, delete and complete tasks
- Tasks ranked High, Medium or Low using clear rules, with the reason shown
- Workload summary with overdue tasks, upcoming deadlines and completion rate
- Input validation and CSV storage, so data is kept between sessions

## Priority Rules

Checked top to bottom, first match wins:

1. Completed: **Completed**
2. Overdue: **High**
3. Due today or tomorrow: **High**
4. Due within 3 days and importance 4 or 5: **High**
5. Due within 7 days: **Medium**
6. Otherwise: **Low**

## How to Run

```
python deadline_rescue.py
```

Requires Python 3. A `tasks.csv` file is created automatically when you add your first task.

## Team

- Avni Jain
- Priyani Kuranjekar
- Priyanka Phogat
- Mehar Grewal
- Siddhi Kaushik
