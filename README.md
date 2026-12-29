# Patito Online Judge: Selenium E2E tests

English · [Español](README.es.md)

End-to-end (E2E) tests for the [Patito online judge](https://github.com/OnlineJudgeBo/patito-client-web): the student website and the [admin panel](https://github.com/OnlineJudgeBo/patito-admin-front). It uses Java, Selenium WebDriver and Cucumber (BDD), with the **Page Object Model** pattern.

## Requirements

- Java 11 or newer (17 or 21 preferred).
- The Patito stack running locally, for example with [`patito-production-deploy`](https://github.com/OnlineJudgeBo/patito-production-deploy): website at <http://localhost:8082/oj/> and panel at <http://localhost:8083/admin/>. The URLs are set in `src/test/resources/application.properties`.

To start with a clean database, `scripts/reset-test-db.sh` drops and recreates the `jol` database of the `patito-db` container with the test data in `scripts/database/`. Do not run it against a real database.

## Running

```bash
./gradlew executeBDDTests                     # every scenario
./gradlew executeBDDTests -Dtags="@smoke"     # one tag only
./gradlew executeBDDTests -Denv=dev           # environment from application.properties (default dev)
./gradlew reExecuteBDDTests                   # runs the failed scenarios again
./gradlew checkstyleTest                      # code style
```

Reports go to `build/reports/cucumber/cucumber.html` and screenshots to `build/reports/screenshots/`.

## Project structure

```text
.
├── build.gradle                  dependencies and tasks
├── config/checkstyle/            Checkstyle rules
├── scripts/                      test database
└── src/test/
    ├── java/bo/juezvirtual/automation/
    │   ├── config/               properties loading
    │   ├── driver/               WebDriver lifecycle
    │   ├── pages/                Page Objects (login, problems, contests...)
    │   ├── steps/                Cucumber steps by module and hooks
    │   ├── tests/                base class
    │   ├── utils/                waits, user data and screenshots
    │   └── runners/              Cucumber runner
    └── resources/
        ├── features/             Gherkin scenarios
        ├── testcases/            .in files to upload test cases
        ├── testdata/             test users (JSON)
        └── application.properties
```
