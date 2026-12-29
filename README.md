**English** · [Русский](https://github.com/BukaShKaZavr/BukaShKaZavr/blob/main/README.ru.md)

# Vladislav Gusev

**Senior QA Engineer / QA Sub-Lead at Saber Interactive** · Game QA since 2020

I was responsible for PC testing on **John Carpenter’s Toxic Commando** across Steam and the Epic Games Store. I worked on the game from early development through post-launch support, combining hands-on testing with day-to-day QA coordination.

## Python test automation

For my **Stellar Burgers** capstone at Yandex Practicum, I tested a web app at three levels. One end-to-end scenario creates a user via the API, places an order in the browser, then checks that the order appears in both the user’s history and the public feed.

| Project | Test coverage | GitHub Actions |
| --- | --- | --- |
| **[UI · 17 cases](https://github.com/BukaShKaZavr/Task_3)** | Checkout, account history and password recovery in Chrome and Firefox. Selenium WebDriver and Page Object. | [![Collect tests](https://github.com/BukaShKaZavr/Task_3/actions/workflows/checks.yml/badge.svg?branch=main)](https://github.com/BukaShKaZavr/Task_3/actions/workflows/checks.yml) |
| **[REST API · 20 cases](https://github.com/BukaShKaZavr/Task_2)** | Registration, authentication, profile updates and invalid orders. Requests, pytest and Allure. | [![Collect tests](https://github.com/BukaShKaZavr/Task_2/actions/workflows/checks.yml/badge.svg?branch=main)](https://github.com/BukaShKaZavr/Task_2/actions/workflows/checks.yml) |
| **[Unit · 19 cases](https://github.com/BukaShKaZavr/Task_1)** | Ingredient order, price calculation and receipts. pytest, unittest.mock and pytest-cov. | [![Unit tests](https://github.com/BukaShKaZavr/Task_1/actions/workflows/checks.yml/badge.svg?branch=main)](https://github.com/BukaShKaZavr/Task_1/actions/workflows/checks.yml) |

CI runs the unit tests and reports line coverage. For API and UI, CI checks that pytest can collect the tests. Full runs use the training environment.

## Game QA experience

- **PC releases** — Prepared builds in Steamworks and Epic Games Developer Portal, created Steam beta branches and checked updates, DLC, Steam Cloud and Steam Deck compatibility.
- **Diagnostics** — Investigated crashes using backend logs, crash dumps and call stacks in Visual Studio. Compared frame rates, CPU and GPU load, and memory use across PC configurations.
- **Team coordination** — Planned daily checks for a QA team that peaked at around 20 people, covered for the QA Lead and helped onboard about five colleagues.

## Learning Journey

These coursework projects show how my approach to testing changed as I learned Python.

1. [qa_python](https://github.com/BukaShKaZavr/qa_python) — I used pytest fixtures and parametrization to test book titles, genres and favorites.
2. [Sprint_5](https://github.com/BukaShKaZavr/Sprint_5/tree/develop) — I wrote Selenium tests for registration, sign-in and posting an ad. The tests interact directly with page elements.
3. [Sprint_6](https://github.com/BukaShKaZavr/Sprint_6) — I moved locators and actions into page objects and tested both entry points to the scooter order form.
4. [Sprint_7](https://github.com/BukaShKaZavr/Sprint_7) — I used Requests to test courier accounts and orders, including how the API handles missing fields and invalid credentials.
