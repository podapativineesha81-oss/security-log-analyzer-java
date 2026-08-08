# Security Log Analyzer (Java)

A simple console-based **Security Log Analyzer** developed using Core Java and Object-Oriented Programming (OOP).

The application allows users to store security logs and analyze them based on severity, status, and log type.

## Features

- Add security logs
- View all security logs
- Analyze logs by severity
- Analyze logs by status
- Search logs by type
- Count low, medium, and high severity logs
- Count new, reviewed, and resolved logs
- Menu-driven interface
- ArrayList-based storage

## Technologies Used

- Java
- Object-Oriented Programming
- ArrayList
- Scanner

## Project Structure

```text
SecurityLogAnalyzer.java
README.md
```

## Compile

```bash
javac SecurityLogAnalyzer.java
```

## Run

```bash
java SecurityLogAnalyzer
```

## Sample Menu

```text
====== Security Log Analyzer ======

1. Add Log
2. View Logs
3. Analyze Severity
4. Analyze Status
5. Search by Log Type
6. Exit
```

## Example

```text
Enter Log ID: 101
Enter Event: Failed Login
Enter Log Type: Authentication
Enter Source: 192.168.1.25
Enter Severity (Low/Medium/High): High
Enter Status (New/Reviewed/Resolved): New

Security Log Added Successfully.
```

## Severity Analysis Example

```text
====== Severity Analysis ======

Low Severity    : 2
Medium Severity : 3
High Severity   : 4
Total Logs      : 9
```

## Concepts Covered

- Classes and Objects
- Constructors
- ArrayList
- Methods
- Loops
- Conditional Statements
- String Comparison
- Data Analysis
- Menu-driven programming

## Future Enhancements

- File handling
- Database integration
- Log timestamps
- IP address validation
- Date-based analysis
- Graphical reports
- Automatic threat detection

## Author

Developed for Java practice and GitHub portfolio building.
