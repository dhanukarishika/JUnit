# JUnit Testing – User Registration Validation

## Project Description

This project focuses on implementing **Unit Testing using JUnit in Java**. It consists of multiple validation tasks designed to validate user registration details such as first name, last name, email address, mobile number, and password.

Each use case is developed independently using a feature-based Git branching strategy. JUnit test cases are written to verify valid and invalid inputs and ensure that each validation rule works as expected.

## Objectives

- Understand and implement unit testing using JUnit.
- Validate user input through individual test cases.
- Apply Test-Driven Development (TDD) principles.
- Understand the usage of assertions and test methods.
- Practice Git branching and version control.
- Verify multiple email samples using parameterized or suitable test cases.

## Use Case Details

| Use Case | Description |
|----------|-------------|
| UC-1 | Validate the first name. |
| UC-2 | Validate the last name. |
| UC-3 | Validate email address format. |
| UC-4 | Validate mobile number format. |
| UC-5, 6, 7, 8 | Validate password requirements, including a minimum of 8 characters. |
| UC-9 | Validate multiple email address samples. |

## Git Branching Strategy

The project follows a structured Git workflow:

- **Main Branch:** Contains the overall workflow summary.
- **Develop Branch:** Contains the initial project skeleton and development structure.
- **Feature Branches:** Each use case is implemented and tested independently before integration.

This branching strategy helps maintain organized development, supports independent feature implementation, and makes code integration easier.

## Technologies Used

- Java
- JUnit 4
- Git
- GitHub
- IntelliJ IDEA / Eclipse

## Testing Approach

Each validation task is tested using JUnit test cases. The test cases cover both positive and negative scenarios to ensure that the validation methods correctly identify valid and invalid inputs.

Assertions are used to compare expected results with actual results and verify the correctness of each validation function.

## Expected Outcome

The project successfully demonstrates how JUnit can be used to test individual Java methods, validate user registration inputs, identify errors, and improve code reliability.

## Conclusion

Through this project, I gained practical experience in writing and executing JUnit test cases, implementing different validation scenarios, and managing project development using Git branches. It helped me understand the importance of unit testing in developing reliable and maintainable Java applications.
