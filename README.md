<h1 align="center">Игорь Рейнт — QA Automation Engineer 👋</h1>
<h3 align="center">Java · Selenide · REST Assured · JUnit 5 · Jenkins · Allure · Selenoid</h3>
<p align="center">📍 Москва (UTC+3) · 🔎 Открыт к предложениям: QA Automation Engineer / SDET (Java)</p>

<p align="center">
  <a href="https://t.me/igorurs"><img src="https://img.shields.io/badge/Telegram-@igorurs-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram"/></a>
  <a href="https://qa.guru"><img src="https://img.shields.io/badge/QA.GURU%20graduate%20·%202026-00875F?style=for-the-badge" alt="QA.GURU graduate"/></a>
</p>

---

### 🧭 Обо мне

Автоматизирую тестирование веб-приложений и REST API на Java. Выпускник школы автоматизации
[QA.GURU](https://qa.guru) (2026). Мне важно не просто написать тест, а собрать вокруг него
процесс: параметризованная сборка в Jenkins, понятная отчётность в Allure, запуск в облачном
Selenoid с видео, уведомления о результате в Telegram, заведение дефектов в Jira.

- 🖥 Собрал UI-фреймворк под тестовые задания вакансий: автотесты реального сайта
  [geoscan.ru](https://www.geoscan.ru) — Page Object, смоук-набор тегом, Jenkins + Selenoid,
  Allure Report и TestOps, интеграции Jira и Telegram.
- 🔌 Пишу API-автотесты на REST Assured с валидацией ответов по JSON Schema (draft-07),
  негативными проверками авторизации и спеками.
- ⚙️ Настраиваю CI: параметризованные Jenkins-сборки (браузер/версия через `-D`-свойства),
  allure-notifications в Telegram.
- 🛠 В pet-проекте автоматизировал выгрузку данных с CPAP-аппарата на NAS — C++, без тест-фреймворков.

---

### 🛠 Стек

**Языки и сборка**

![Java](https://img.shields.io/badge/Java%2017-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Gradle](https://img.shields.io/badge/Gradle-02303A?style=flat-square&logo=gradle&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

**UI-автоматизация**

![Selenide](https://img.shields.io/badge/Selenide-43B02A?style=flat-square)
![Selenium](https://img.shields.io/badge/Selenium-43B02A?style=flat-square&logo=selenium&logoColor=white)
![JUnit 5](https://img.shields.io/badge/JUnit%205-25A162?style=flat-square)
![Selenoid](https://img.shields.io/badge/Selenoid-2496ED?style=flat-square)

**API-тестирование**

![REST Assured](https://custom-icon-badges.demolab.com/badge/REST%20Assured-D6002F?style=flat-square)
![JSON Schema](https://img.shields.io/badge/JSON%20Schema-F80081?style=flat-square)
![HTTP](https://img.shields.io/badge/HTTP-005F9E?style=flat-square)

**CI/CD, отчётность, окружение**

![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white)
![Allure Report](https://img.shields.io/badge/Allure%20Report-FF6B35?style=flat-square)
![Allure TestOps](https://img.shields.io/badge/Allure%20TestOps-00875F?style=flat-square)
![Jira](https://img.shields.io/badge/Jira-0052CC?style=flat-square&logo=jira&logoColor=white)
![Telegram Bot API](https://img.shields.io/badge/Telegram%20Bot-2CA5E0?style=flat-square&logo=telegram&logoColor=white)

---

### 🚀 Избранные проекты

| Проект | Стек | Что показывает |
| :--- | :--- | :--- |
| [ready_project_for_test_exam](https://github.com/Electroniktm/ready_project_for_test_exam)<br>[![build](https://github.com/Electroniktm/ready_project_for_test_exam/actions/workflows/build.yml/badge.svg)](https://github.com/Electroniktm/ready_project_for_test_exam/actions/workflows/build.yml) | Java · Selenide · JUnit 5 · Jenkins · Allure · Selenoid | Готовый проект под тестовые задания вакансий: автотесты реального сайта, видео прогонов, отчёты Allure, интеграции Jira/Telegram. В README — полная инструкция запуска |
| [rest_api_rest_assured_tests_1](https://github.com/Electroniktm/rest_api_rest_assured_tests_1) ⭐3<br>[![build](https://github.com/Electroniktm/rest_api_rest_assured_tests_1/actions/workflows/build.yml/badge.svg)](https://github.com/Electroniktm/rest_api_rest_assured_tests_1/actions/workflows/build.yml) | Java · REST Assured · JSON Schema · JUnit 5 | API-автотесты с валидацией схемы ответов, негативными проверками авторизации и спеками |
| [telegram-parametr-jenkins-loading-ui-tests](https://github.com/Electroniktm/telegram-parametr-jenkins-loading-ui-tests)<br>[![build](https://github.com/Electroniktm/telegram-parametr-jenkins-loading-ui-tests/actions/workflows/build.yml/badge.svg)](https://github.com/Electroniktm/telegram-parametr-jenkins-loading-ui-tests/actions/workflows/build.yml) | Jenkins · Selenide · JavaFaker · Allure | Параметризованная CI-сборка UI-тестов: браузер и версия прилетают `-D`-свойствами, результат — в Allure и Telegram |
| [CipapSdWiFiDataTransfer](https://github.com/Electroniktm/CipapSdWiFiDataTransfer) | C++ · SD-WiFi · NAS | Пет-автоматизация «из жизни»: выгрузка данных сна с CPAP-аппарата — умею решать задачи за пределами тест-фреймворков |

---

### 📄 Тестовая документация

- [Ручная разведка сайта перед автоматизацией (geoscan.ru)](https://gist.github.com/Electroniktm/6c2bab50aca79550c46cc80f4a01f69e) —
  что проверил в браузере руками до написания тестов: структура, селекторы форм, honeypot-поля
  и гео-редиректы, которые учли в автотестах.

---

### 📂 Остальные работы

<details>
<summary><b>Учебные проекты QA.GURU по модулям — развернуть</b></summary>

**UI-автоматизация (Selenide):** [parametr-jenkins-loading-ui-tests](https://github.com/Electroniktm/parametr-jenkins-loading-ui-tests) · [jenkins-loading-ui-tests](https://github.com/Electroniktm/jenkins-loading-ui-tests) · [allure-reports-selenide-github-issue](https://github.com/Electroniktm/allure-reports-selenide-github-issue) · [java-registration-form-tests-page-object-rand-data](https://github.com/Electroniktm/java-registration-form-tests-page-object-rand-data) · [jenkins-allure-java-registration-form-tests-page-object-rand-data](https://github.com/Electroniktm/jenkins-allure-java-registration-form-tests-page-object-rand-data) · [java-registration-form-tests-page-object](https://github.com/Electroniktm/java-registration-form-tests-page-object) · [java-registration-form-tests-test-data](https://github.com/Electroniktm/java-registration-form-tests-test-data) · [java-registration-form-tests-demoqa](https://github.com/Electroniktm/java-registration-form-tests-demoqa) · [parametr_junit_tests](https://github.com/Electroniktm/parametr_junit_tests) · [java-one-page-tests](https://github.com/Electroniktm/java-one-page-tests)

**Java:** [osnovi_java_1](https://github.com/Electroniktm/osnovi_java_1) · [getting-started-java](https://github.com/Electroniktm/getting-started-java)

</details>

---

---

### 🇬🇧 English

I automate testing of web applications and REST APIs with **Java 17, Selenide, REST Assured, JUnit 5**.
QA.GURU automation school graduate (2026), based in Moscow — open to QA Automation Engineer / SDET
roles (office or remote). I care about the process around the test, not just the test itself:
parameterized Jenkins jobs, Allure Report / TestOps reporting, cloud Selenoid runs with video,
Telegram notifications, Jira integration. See the Featured Projects table above — every repo has a
full README with run instructions and report screenshots.

📩 <a href="https://t.me/igorurs">Telegram @igorurs</a> — fastest way to reach me.

---

Ищу команду, где автоматизация действительно влияет на качество.
Пишите в <a href="https://t.me/igorurs">Telegram</a> — отвечаю быстро.
