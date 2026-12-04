# BstackDemo Automation Framework

A Web UI test automation framework for the [BrowserStack demo e-commerce application](https://bstackdemo.com), built with **Maven** and **TestNG**. It runs automated test scenarios against the shopping flow and saves execution reports and screenshots after each run.

## Why this project

Manually clicking through a shopping flow before every release is slow and easy to get wrong. This framework automates those checks so they run the same way every time, and leaves behind reports and screenshots that show what happened.

## Tech stack

| Area | Tool |
|---|---|
| Language | Java |
| Test runner | TestNG |
| Build and dependencies | Maven |
| Browser automation | Selenium WebDriver |
| Reporting | Extent Reports |
| IDE | Eclipse |
| Version control | Git and GitHub |

## Project structure

```
BstackDemo_Automation_Framework
├── src/            # Framework code and test classes
├── testng.xml      # TestNG suite configuration
├── pom.xml         # Maven dependencies and build setup
├── TestReports/    # Execution reports generated after each run
└── screenshots/    # Screenshots captured during test runs
```

## Features

- Maven project that manages dependencies and the build
- TestNG suite configuration to control which tests run
- Execution reports saved in `TestReports/`
- Screenshots saved in `screenshots/` as test evidence
- Organized project structure that is easy to extend with new tests

## Getting started

### Prerequisites

- Java JDK 8 or higher
- Maven
- A supported browser installed (for example Chrome)
- Eclipse or any Java IDE (optional)

### Setup

```bash
git clone https://github.com/Madhavi-id3/BstackDemo_Automation_Framework.git
cd BstackDemo_Automation_Framework
mvn clean install -DskipTests
```

### Run the tests

From Eclipse: right-click `testng.xml` and choose **Run As > TestNG Suite**.

From the command line:

```bash
mvn clean test
```

## Reports and screenshots

After a run, open the latest report from the `TestReports/` folder in your browser. Screenshots are saved in the `screenshots/` folder.

## What I learned

- A framework is more than test scripts: structure, reports and evidence make test results trustworthy.
- Keeping configuration, test code and outputs in separate places makes the project easier to maintain.

## Future improvements

- Run the suite in CI with GitHub Actions or Jenkins
- Run tests across multiple browsers
- Add data-driven testing
- Add parallel execution

## Author

**Madhavi Vempati**
QA Automation | [GitHub](https://github.com/Madhavi-id3)
