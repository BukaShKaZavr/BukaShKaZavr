[English](https://github.com/BukaShKaZavr/BukaShKaZavr/blob/main/README.md) · **Русский**

# Владислав Гусев

**Senior QA Engineer / QA Sub-Lead в Saber Interactive** · Тестирую игры с 2020 года

Отвечал за тестирование PC-версии **John Carpenter’s Toxic Commando** в Steam и Epic Games Store. Работал над игрой с ранних этапов разработки до поддержки после релиза. Совмещал ручное тестирование с ежедневной координацией работы QA-команды.

## Автоматизация тестирования на Python

В дипломном проекте Яндекс Практикума **Stellar Burgers** я тестировал веб-приложение на трёх уровнях. В одном из сквозных сценариев тест создаёт пользователя через API, оформляет заказ в браузере и проверяет, что заказ виден в истории пользователя и общей ленте.

| Проект | Что проверяю | GitHub Actions |
| --- | --- | --- |
| **[UI · 17 кейсов](https://github.com/BukaShKaZavr/Task_3)** | Оформление заказа, история заказов и восстановление пароля в Chrome и Firefox. Selenium WebDriver и Page Object. | [![Collect tests](https://github.com/BukaShKaZavr/Task_3/actions/workflows/checks.yml/badge.svg?branch=main)](https://github.com/BukaShKaZavr/Task_3/actions/workflows/checks.yml) |
| **[REST API · 20 кейсов](https://github.com/BukaShKaZavr/Task_2)** | Регистрация, авторизация, изменение профиля и ошибки при заказе. Requests, pytest и Allure. | [![Collect tests](https://github.com/BukaShKaZavr/Task_2/actions/workflows/checks.yml/badge.svg?branch=main)](https://github.com/BukaShKaZavr/Task_2/actions/workflows/checks.yml) |
| **[Unit · 19 кейсов](https://github.com/BukaShKaZavr/Task_1)** | Порядок ингредиентов, расчёт стоимости и формирование чека. pytest, unittest.mock и pytest-cov. | [![Unit tests](https://github.com/BukaShKaZavr/Task_1/actions/workflows/checks.yml/badge.svg?branch=main)](https://github.com/BukaShKaZavr/Task_1/actions/workflows/checks.yml) |

CI запускает юнит-тесты и показывает покрытие строк кода. Для API и UI в CI проверяется сбор тестов через pytest. Полный прогон требует доступа к учебному стенду.

## Опыт в GameDev

- **Подготовка PC-релизов** — готовил сборки в Steamworks и Epic Games Developer Portal, создавал бета-ветки Steam, проверял обновления, DLC, Steam Cloud и совместимость со Steam Deck.
- **Диагностика** — разбирал сбои по серверным логам, дампам и стеку вызовов в Visual Studio. Сравнивал FPS, загрузку CPU и GPU, расход памяти на разных конфигурациях ПК.
- **Координация команды** — планировал ежедневные проверки для QA-команды, в которой на пике было около 20 человек. Замещал QA Lead и помог адаптироваться примерно пяти коллегам.

## Как я учился автоматизации

В этих учебных проектах видно, как менялся мой подход к написанию тестов на Python.

1. [qa_python](https://github.com/BukaShKaZavr/qa_python) — применил фикстуры и параметризацию pytest для проверки названий книг, жанров и избранного.
2. [Sprint_5](https://github.com/BukaShKaZavr/Sprint_5/tree/develop) — написал на Selenium тесты регистрации, входа и публикации объявлений. В этих тестах я работал с элементами страницы напрямую.
3. [Sprint_6](https://github.com/BukaShKaZavr/Sprint_6) — вынес локаторы и действия со страницами в отдельные классы по модели Page Object. Проверил оба пути к форме заказа самоката.
4. [Sprint_7](https://github.com/BukaShKaZavr/Sprint_7) — с помощью Requests проверял API курьеров и заказов, в том числе ответы на запросы с пропущенными полями и неверными данными для входа.
