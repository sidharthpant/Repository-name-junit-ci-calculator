# JUnit CI Calculator Assignment

This Maven project contains:
- A `Calculator` class
- Five JUnit 5 tests
- A GitHub Actions workflow that runs the tests on every push and pull request

## Run locally

Open a terminal in this folder and run:

```bash
mvn test
```

A successful run should contain:

```text
Tests run: 5, Failures: 0, Errors: 0, Skipped: 0
BUILD SUCCESS
```

## Run in GitHub Actions

1. Create a new empty GitHub repository.
2. Upload all files and folders from this project, including the hidden `.github` folder.
3. Commit the files.
4. Open the repository's **Actions** tab.
5. Open the **Java CI with Maven** workflow run.
6. Open the **Run JUnit tests** step.
7. Copy the actual success lines into the Coursera answer box.

Do not submit a made-up success log. Use the text from your real workflow run.
