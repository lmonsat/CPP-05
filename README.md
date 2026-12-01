# C++ Module 05

Repetition and Exceptions in **C++98** (42 Common Core).  
This module covers exception handling (`try` / `catch` / `throw`), custom nested exception classes inheriting from `std::exception`, abstract classes, polymorphism, and factory-style object creation.

All exercises compile with `c++` using `-std=c++98 -Wall -Wextra -Werror`.

---

## Project Structure

```text
CPP-05/
├── en.subject .pdf
├── ex00/
│   ├── Makefile
│   ├── Bureaucrat.hpp
│   ├── Bureaucrat.cpp
│   └── main.cpp
├── ex01/
│   ├── Makefile
│   ├── Bureaucrat.hpp
│   ├── Bureaucrat.cpp
│   ├── Form.hpp
│   ├── Form.cpp
│   └── main.cpp
├── ex02/
│   ├── Makefile
│   ├── Bureaucrat.hpp
│   ├── Bureaucrat.cpp
│   ├── AForm.hpp
│   ├── AForm.cpp
│   ├── ShrubberyCreationForm.hpp
│   ├── ShrubberyCreationForm.cpp
│   ├── RobotomyRequestForm.hpp
│   ├── RobotomyRequestForm.cpp
│   ├── PresidentialPardonForm.hpp
│   ├── PresidentialPardonForm.cpp
│   └── main.cpp
└── ex03/
    ├── Makefile
    ├── Bureaucrat.hpp
    ├── Bureaucrat.cpp
    ├── AForm.hpp
    ├── AForm.cpp
    ├── ShrubberyCreationForm.hpp
    ├── ShrubberyCreationForm.cpp
    ├── RobotomyRequestForm.hpp
    ├── RobotomyRequestForm.cpp
    ├── PresidentialPardonForm.hpp
    ├── PresidentialPardonForm.cpp
    ├── Intern.hpp
    ├── Intern.cpp
    └── main.cpp
```

---

## Exercises

### ex00: Mommy, when I grow up, I want to be a bureaucrat!

Implements the `Bureaucrat` class in Orthodox Canonical Form with a name (`_name`) and a grade (`_grade`) ranging from **1** (highest) to **150** (lowest).

- Throws `Bureaucrat::GradeTooHighException` if the grade is `< 1` and `Bureaucrat::GradeTooLowException` if the grade is `> 150` (both inheriting from `std::exception`).
- Provides `getName()`, `setName()`, `getGrade()`, and `setGrade()`.
- Overloads `operator<<` to print `<name>, bureaucrat grade <grade>`.

**Build & Run:**
```bash
cd ex00
make
./Bureaucrat
```

---

### ex01: Form up, maggots!

Introduces the `Form` class (Orthodox Canonical Form) and connects it with `Bureaucrat` signing.

- `Form` stores private attributes: `_name`, `_isSigned` (initialized to `false`), `_gradeRequiredToSign`, and `_gradeRequiredToExec`, with getters, setters (`setName`, `setIsSigned`), `GradeTooHighException`, `GradeTooLowException`, and `operator<<`.
- `Form::beSigned(Bureaucrat &b)` marks the form as signed if the bureaucrat's grade is `<= _gradeRequiredToSign`, otherwise throws `Form::GradeTooLowException`.
- `Bureaucrat::signForm(Form &f)` delegates signing to `f.beSigned(*this)`.

**Build & Run:**
```bash
cd ex01
make
./Bureaucrat
```

---

### ex02: No, you need form 28B, not 28C...

Converts `Form` into the abstract base class `AForm` (with a pure virtual `execute(Bureaucrat const &executor) const = 0` and `AForm::NotSignedException`) and adds `Bureaucrat::executeForm(AForm const &form) const`.

Implements three concrete form classes, each taking a `target` string in its constructor:
- `ShrubberyCreationForm` (sign: `145`, exec: `137`): creates `<target>_shrubbery` in the working directory and writes an ASCII tree into it.
- `RobotomyRequestForm` (sign: `72`, exec: `45`): prints drilling noises and outputs whether `<target>` was robotomized or failed.
- `PresidentialPardonForm` (sign: `25`, exec: `5`): prints `<target> has been pardoned by Zaphod Beeblebrox.`.

**Build & Run:**
```bash
cd ex02
make
./Bureaucrat
```

---

### ex03: At least this beats coffee-making

Adds the `Intern` class (Orthodox Canonical Form) with `makeForm(std::string formName, std::string targetForm)`.

- Normalizes `formName` to lowercase and maps it via an enum `switch` to instantiate:
  - `"shrubbery creation"` -> `ShrubberyCreationForm`
  - `"robotomy request"` -> `RobotomyRequestForm`
  - `"presidential pardon"` -> `PresidentialPardonForm`
- Prints `Intern creates <formName>` on success and returns the allocated `AForm *`, or returns `NULL` for unknown form names.

**Build & Run:**
```bash
cd ex03
make
./Bureaucrat
```

---

## Makefile Targets

All exercises (`ex00`, `ex01`, `ex02`, and `ex03`) provide standard Makefile rules:
- `make` / `make all`: builds the `Bureaucrat` executable
- `make clean`: removes object files
- `make fclean`: removes object files and the executable
- `make re`: rebuilds from scratch

## Author
Lilian Monsat

[LinkedIn](https://www.linkedin.com/in/lilian-monsat)

## 42 School

This project was developed as part of the school's curriculum (https://42luxembourg.lu/).