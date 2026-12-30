<div align="center">

# Food Court Management

Console application for the staff, restaurants and menus of a food court

<img alt="Java" src="https://img.shields.io/badge/Java-B07219?style=flat-square&logo=openjdk&logoColor=white">

</div>

## Features

- Add, remove, list and search employees
- Manage restaurants and their food items
- Add stock and sell items, with a history written to a text file

## Design

| Part | Role |
|---|---|
| `classes/` | `FoodCourt` holds restaurants and employees; `Restaurant` holds food items; `MainDish` and `Appetiziers` extend `FoodItem` |
| `interfaces/` | Operations for employees, restaurants, food items and quantity |
| `fileio/` | Reading and writing the history file |
| `Start.java` | Menu and program entry |

## Run it

```bash
cd Project
javac Start.java
java Start
```

Built from an Object Oriented Programming 1 sample brief at American International University-Bangladesh (AIUB). The brief is included as a PDF.

---

<div align="center">

<a href="https://github.com/siam1234-Brand">Md. Mahabubur Rahaman Siam</a> | <a href="https://www.linkedin.com/in/md-mahabubur-rahaman-siam-47a283380">LinkedIn</a>

</div>
