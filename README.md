# The Vault: bank account console app

A Java console application that manages bank accounts: create and delete accounts, deposit, withdraw and show balances. Built as a course assignment (Java OOP exercise, 2023).

## Features

- `BaseAccount` with balance, deposit and withdrawal; negative amounts are rejected.
- `SalaryAccount` extends `BaseAccount`.
- `CreditAccount` extends `BaseAccount` with a 5,000 credit limit; deposits pay off used credit before the balance grows.
- `Bank` and `Main` provide a Swedish-language text menu.

## Tech stack

Java 17, Maven.

## How to run

```bash
mvn compile exec:java -Dexec.mainClass=se.dsve.Main
```

Or open the project in an IDE and run `se.dsve.Main`.

## Notes

The assignment brief and requirements are in [documentation/](documentation/) and [ProjectSubmission.md](ProjectSubmission.md) (Swedish). The starter code was provided by the course.
