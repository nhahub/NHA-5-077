# SauceDemo E-Commerce QA Testing

Graduation project – Digital Egypt Pioneers Initiative (DEPI), Round 5, Software Testing track.
Instructor: **Ahmed Essam**

We tested [SauceDemo](https://www.saucedemo.com), a demo online store with defects built in on purpose, using manual, automated, database, API and performance testing.

## Results at a glance

| | |
|---|---|
| Modules | 6 (Login, Products, Cart, Checkout, Navigation, Menu) |
| Requirements | 120 (20 per module), 4 sprints |
| Test cases | 659, written and run in Jira |
| Bugs | 63 (38 High priority) |
| User-specific bugs | 36 of 63 appear only for special accounts |
| Automation | Selenium + Java + TestNG, Page Object Model, all 6 modules |

## Team

| Member | Module | Specialty |
|---|---|---|
| Ibrahim Abdelmoaty (Team Leader) | Products | Jira: test cases, bugs, traceability |
| Esraa Ibrahim (Automation Lead) | Cart | Automation framework and full suite |
| Esraa Samy | Checkout | API testing (Postman) |
| Menna Tallah Magdy | Login | Performance testing (JMeter) |
| Osama Raafat | Navigation | Database testing (MySQL) |
| Samiha ElShahat | Menu | Menu and Reset App State |

## Repository contents

| File | Contents |
|---|---|
| `SauceDemo-Final-POM/` | Automation source code |
| `SauceDemo Project Proposal.docx` | Project proposal |
| `SauceDemo Project Documentation.pdf` | Full project documentation |
| `SauceDemo Test Plan.pdf` | Test plan |
| `SauceDemo Testing Roadmap.png` | Infographic |
| `SauceDemo QA Testing Project.pptx` | Final presentation |

## Tools

Jira · Selenium WebDriver · Java · Maven · TestNG · IntelliJ IDEA · MySQL / phpMyAdmin · Postman · Apache JMeter · Git / GitHub

## Running the automation

**Requirements:** Java JDK 11+, Maven, Google Chrome with a matching ChromeDriver.

```bash
cd SauceDemo-Final-POM
mvn clean test
```

Or open the folder in IntelliJ IDEA as a Maven project and run any test class.
Results are written to `target/surefire-reports`.

## Project structure (Page Object Model)

- **Pages:** one class per SauceDemo page, holding its locators and actions
- **Tests:** one test class per module
- **Base classes:** shared browser setup and teardown
