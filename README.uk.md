# Google Apps Script Runtime Emulator & Edge Gateway

[![English](https://img.shields.io/badge/lang-English-red.svg)](./README.md)

Гібридне середовище виконання Google Apps Script (GAS) на Node.js / TypeScript. Проєкт поєднує локальну емуляцію синхронного API, двосторонню синхронізацію з Google Sheets / MySQL та інтеграцію з Cloudflare для маршрутизації Webhook-запитів.

## Технологічний стек

- **Мова та рантайм:** TypeScript, Node.js (ESM), пісочниця Node.js `vm`
- **Збірка та інструменти:** `tsup`, `tsx`, `tsc-alias`, `cpx`
- **База даних та хмарні API:** MySQL (`mysql2`), Google Sheets API (`googleapis`)
- **Синхронна емуляція:** `synckit`, `sync-fetch`
- **Edge-маршрутизація:** Cloudflare Workers, Cloudflare Tunnel, `wrangler`
- **Тестування:** Jest (`ts-jest`), Vitest (`@cloudflare/vitest-pool-workers`)

## Проблема та рішення

Офіційне хмарне середовище Google Apps Script має суворі обмеження: ліміти часу виконання, обмежену кількість API-запитів та відсутність зручного локального тестування/дебагу.

## Детальний опис проблем

Хмарне середовище Google Apps Script має серйозні обмеження для розробки:
- **Неможливість локально тестувати та CI/CD:** Код доводиться деплоїти в хмару Google при кожному білді, що суттєво уповільнює розробку.
- **Жорсткі обмеження виконання:** Google має квоти на виконання скриптів, час їхнього виконання та кількість викликів.
- **Повільне виконання коду:** Середовище має **Cold Start**, що займає 10–15 секунд перед першим запуском, а всі подальші виклики навіть при своїй легкості виконуються в середньому за 3–7 секунд.

### Вирішення проблем
1. **Локальна розробка та дебаг:** Дозволяє виконувати, тестувати та дебажити GAS-скрипти на локальній машині (через Node.js) без постійних деплоїв у Google.
2. **Синхронна емуляція GAS API:** Повна імітація специфічної синхронної поведінки Google Apps Script (наприклад, `UrlFetchApp.fetch`, `CacheService`, `PropertiesService`) без необхідності переписувати код під `async/await`.
3. **Власна база даних:** Модуль `SpreadsheetApp` перенаправляє операції з таблицями у локальну MySQL БД з підтримкою транзакцій, що забезпечує миттєвий відгук і відсутність лімітів Google Sheets API.
4. **Ізольоване виконання:** Підтримка запуску Google Script (JavaScript) коду у пісочниці (Node.js `vm`), що дозволяє безпечно виконувати зовнішній скрипт у локальному середовищі.
5. **Гібридна маршрутизація (Cloudflare Tunnel):**
  - Коли локальний ПК знаходиться в мережі, Cloudflare Worker перенаправляє вхідні `Webhook-запити` на локальне Node.js оточення.
  - Це дозволяє обходити хмарні ліміти GAS і виконувати обробку даних локально зі значно швидшою роботою, ніж у GAS-оточенні.
6. **Двостороння синхронізація (Google Sheets <-> MySQL):**
  - Робота з даними здійснюється через локальну MySQL БД для миттєвого відгуку.
  - Реалізовано механізм синхронізації змін із реальними Google Spreadsheets у фоновому режимі через `Google Sheets API`.

### Як це працює? Приклад використання:
* **Коли ПК увімкнений:** Cloudflare тунелює вхідні Webhook-запити від Telegram безпосередньо на локальний Node.js сервер. Бот відповідає **миттєво**, а дані зберігаються у локальній БД та поступово по черзі надходять до `Google Sheets API` у фоновому режимі.
* **Коли ПК вимкнений:** Запити автоматично приймаються хмарою Google Apps Script. Бот продовжує працювати без зупинки 24/7, використовуючи синхронізовані дані з Google Sheets як базу даних.
* **Двостороння синхронізація:** Дані між MySQL та Google Sheets синхронізуються, що забезпечує актуальність стану бота в обох середовищах.

---
## Схема архітектури
![Схема архітектури](./assets/GAS.Emulator.drawio.png)

# Статус підтримки методів

Нижче наведено таблицю відповідності реалізованих методів до оригінального API Google Apps Script.

## WebApps

<table style="width: 100%; border-collapse: collapse; font-family: sans-serif;">
  <thead>
    <tr style="background-color: #f2f2f2; border-bottom: 2px solid #ddd;">
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Метод</th>
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Статус</th>
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Опис</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>doPost</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Повністю</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Подібна поведінка як у Google Apps Script doPost функції.</td>
    </tr>
  </tbody>
</table>

## Utilities

<table style="width: 100%; border-collapse: collapse; font-family: sans-serif;">
  <thead>
    <tr style="background-color: #f2f2f2; border-bottom: 2px solid #ddd;">
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Метод</th>
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Статус</th>
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Опис</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>computeDigest</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #fff9c4; color: #856404; font-weight: bold; text-align: center;">Частково</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Підтримує основні алгоритми (MD5, SHA-1, SHA-256 та ін.). <strong>Не підтримує MD2</strong>.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>base64Encode</code> / <code>Decode</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Повністю</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Повна підтримка з урахуванням <code>Charset</code> та знакових байтів (<code>Int8Array</code>).</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>base64EncodeWebSafe</code> / <code>DecodeWebSafe</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Повністю</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Коректна обробка символів <code>-</code>, <code>_</code> згідно зі стандартом.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>getUuid</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Повністю</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Використовує нативний <code>crypto.randomUUID()</code>.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>formatDate</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #fff9c4; color: #856404; font-weight: bold; text-align: center;">Частково</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Підтримує лише основні токени. Не підтримує екранування лапками.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>parseDate</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #fff9c4; color: #856404; font-weight: bold; text-align: center;">Частково</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Підтримує основні токени розбору через регулярні вирази. Не підтримує екранування символів одинарними лапками.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>newBlob</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Повністю</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Реалізовано всі перевантаження для рядків та масивів байтів.</td>
    </tr>
  </tbody>
</table>

---

## UrlFetchApp

<table style="width: 100%; border-collapse: collapse; font-family: sans-serif;">
  <thead>
    <tr style="background-color: #f2f2f2; border-bottom: 2px solid #ddd;">
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Метод</th>
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Статус</th>
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Опис</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>fetch(url, params)</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Повністю</td>
      <td style="padding: 10px; border: 1px solid #ddd;"><b>Синхронний виклик.</b> Підтримує нормалізацію заголовків до нижнього регістру та автоматичну обробку <code>payload</code>.</td>
    </tr>
  </tbody>
</table>

---

## Blob & HTTPResponse

<table style="width: 100%; border-collapse: collapse; font-family: sans-serif;">
  <thead>
    <tr style="background-color: #f2f2f2; border-bottom: 2px solid #ddd;">
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Метод</th>
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Статус</th>
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Опис</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>getHeaders()</code> / <code>getAllHeaders()</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Повністю</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Коректна емуляція ключів у нижньому регістрі. <code>getAllHeaders</code> підтримує масиви значень.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>getContentText()</code> / <code>getContent()</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Повністю</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Синхронне отримання даних у вигляді рядка або знакового масиву (Int8).</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>getAs(type)</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #fff9c4; color: #856404; font-weight: bold; text-align: center;">Частково</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Змінює MIME-тип. Конвертація вмісту (напр. Google Doc -> PDF) не підтримується.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>isGoogleType()</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #ffcccc; color: #cc0000; font-weight: bold; text-align: center;">Ні</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Завжди <code>false</code>.</td>
    </tr>
  </tbody>
</table>

---

## CacheService & Cache

<table style="width: 100%; border-collapse: collapse; font-family: sans-serif;">
  <thead>
    <tr style="background-color: #f2f2f2; border-bottom: 2px solid #ddd;">
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Метод</th>
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Статус</th>
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Опис</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>getScriptCache()</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Повністю</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Повертає інстанс кешу. Реалізовано як Singleton у межах життєвого циклу емулятора.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>get(key)</code> / <code>getAll(keys)</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Повністю</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Синхронне отримання значень. Автоматично повертає <code>null</code>, якщо термін дії (expirationInSeconds) вичерпано.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>put(key, value, expirationInSeconds)</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Повністю</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Сувора перевірка лімітів: ключ до 250 симв., значення до 100KB. Реалізовано ліміт у 1000 записів із витісненням за expirationInSeconds.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>putAll(values, expirationInSeconds)</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Повністю</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Масовий запис об'єкта ключ-значення з валідацією кожного елемента.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>remove(key)</code> / <code>removeAll(keys)</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Повністю</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Видалення одного або декількох записів зі сховища.</td>
    </tr>
  </tbody>
</table>

---

## SpreadsheetApp

<table style="width: 100%; border-collapse: collapse; font-family: sans-serif;">
  <thead>
    <tr style="background-color: #f2f2f2; border-bottom: 2px solid #ddd;">
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Метод / Об'єкт</th>
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Статус</th>
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Опис</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>openById(id)</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Повністю</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Перевіряє існування таблиці синхронним запитом до MySQL. Кешує знайдені інстанси таблиць у внутрішній <code>Map</code>.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>getActive()</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Повністю</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Повертає поточну активну таблицю на основі параметра ідентифікатора з файлу конфігурації <code>config.json</code>.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>flush()</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Повністю</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Працює як безпечна порожня функція-заглушка (no-op), оскільки всі операції запису в емуляторі виконуються в базу даних миттєво.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>getUi()</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #ffcccc; color: #cc0000; font-weight: bold; text-align: center;">Ні</td>
      <td style="padding: 10px; border: 1px solid #ddd;"><b>Не підтримується.</b> Завжди викидає виключення, оскільки емулятор призначений для роботи в консольному (headless) середовищі.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>Menu</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #ffcccc; color: #cc0000; font-weight: bold; text-align: center;">Ні</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Методи <code>addItem</code> та <code>addToUi</code> викидають помилки виконання, інтерфейси користувача ігноруються.</td>
    </tr>
  </tbody>
</table>

---

## Spreadsheet

<table style="width: 100%; border-collapse: collapse; font-family: sans-serif;">
  <thead>
    <tr style="background-color: #f2f2f2; border-bottom: 2px solid #ddd;">
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Метод / Об'єкт</th>
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Статус</th>
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Опис</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>getId()</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Повністю</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Повертає текстовий ідентифікатор таблиці, що відповідає оригінальному Google Spreadsheet ID.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>getSheetByName(name)</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Повністю</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Ініціалізує кеш аркушів (якщо не завантажено) та виконує миттєвий пошук об'єкта <code>Sheet</code> за назвою в оперативній пам'яті (<code>Map</code>).</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>getSheetById(id)</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #fff9c4; color: #b78103; font-weight: bold; text-align: center;">Обмежено</td>
      <td style="padding: 10px; border: 1px solid #ddd;"><b>Працює локально.</b> Знаходить аркуш за id у Мапі. <i>Важливо:</i> оскільки при виклику insertSheet ID новому аркушу надається випадковий.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>getSheets()</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Повністю</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Повертає масив усіх існуючих аркушів таблиці, відсортованих у порядку їхнього відображення.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>insertSheet(...)</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Повністю</td>
      <td style="padding: 10px; border: 1px solid #ddd;">
        Повна колекція з 8 оригінальних перевантажень GAS. Створює новий аркуш, автоматично посуваючи індекси існуючих.
      </td>
    </tr>
  </tbody>
</table>

---

## Sheet

<table style="width: 100%; border-collapse: collapse; font-family: sans-serif;">
  <thead>
    <tr style="background-color: #f2f2f2; border-bottom: 2px solid #ddd;">
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Метод / Об'єкт</th>
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Статус</th>
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Опис</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>getName()</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Повністю</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Повертає ім'я аркуша.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>getSheetName()</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Повністю</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Повертає ім'я аркуша.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>getParent()</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Повністю</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Повертає Spreadsheet таблицю де знаходиться аркуш.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>getSheetId()</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #fff9c4; color: #b78103; font-weight: bold; text-align: center;">Обмежено</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Повертає ідентифікатор аркуша! ЗАУВАЖТЕ! Створений аркуш отримує ідентифікатор всередині емулятора, і ніяк не синхронізується з ніякими зовнішніми сервісами.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>getIndex()</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Повністю</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Повертає індекс положення аркуша у списку таблиці.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>appendRow()</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Повністю</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Додає у кінець аркуша рядок з даними.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>getLastRow()</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Повністю</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Повертає останній рядок де містяться дані.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>getLastColumn()</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Повністю</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Повертає номер останньої колонки де містяться дані.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>deleteColumn()</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Повністю</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Видаляє вказану колонку чи колонки та зсуває вліво всі колонки, які були праворуч від видаленої. Функція повністю трансакційна.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>deleteRows()</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Повністю</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Видаляє вказаний рядок чи рядки та зсуває вверх всі рядки, які були нижче від видаленого. Функція повністю трансакційна.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>clearContents()</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Повністю</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Видаляє весь вміст аркуша.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>insertColumns()</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Повністю</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Зсуває колонки у заданому індексі на певну кількість колонок. У самій базі даних записи без даних не існують, тому емулятор лише зсуває колонки вправо.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>getRange()</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Повністю</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Повертає область аркуша.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>moveColumns()</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Повністю</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Переміщає колонки у новий заданий індекс.</td>
    </tr>
  </tbody>
</table>

---

## Range

<table style="width: 100%; border-collapse: collapse; font-family: sans-serif;">
  <thead>
    <tr style="background-color: #f2f2f2; border-bottom: 2px solid #ddd;">
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Метод / Об'єкт</th>
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Статус</th>
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Опис</th>
    </tr>
  </thead>
  <tbody>
      <tr>
        <td style="padding: 10px; border: 1px solid #ddd;"><code>getColumn()</code></td>
        <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Повністю</td>
        <td style="padding: 10px; border: 1px solid #ddd;">Повертає початкову позицію стовпця для цього діапазону.</td>
      </tr>
      <tr>
        <td style="padding: 10px; border: 1px solid #ddd;"><code>getRow()</code></td>
        <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Повністю</td>
        <td style="padding: 10px; border: 1px solid #ddd;">Повертає початкову позицію рядка для цього діапазону.</td>
      </tr>
      <tr>
        <td style="padding: 10px; border: 1px solid #ddd;"><code>getNumRows()</code></td>
        <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Повністю</td>
        <td style="padding: 10px; border: 1px solid #ddd;">Повертає кількість рядків у діапазоні.</td>
      </tr>
      <tr>
        <td style="padding: 10px; border: 1px solid #ddd;"><code>getNumColumns()</code></td>
        <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Повністю</td>
        <td style="padding: 10px; border: 1px solid #ddd;">Повертає кількість стовпців у діапазоні.</td>
      </tr>
      <tr>
        <td style="padding: 10px; border: 1px solid #ddd;"><code>getSheet()</code></td>
        <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Повністю</td>
        <td style="padding: 10px; border: 1px solid #ddd;">Повертає аркуш діапазону.</td>
      </tr>
      <tr>
        <td style="padding: 10px; border: 1px solid #ddd;"><code>getValue()</code></td>
        <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Повністю</td>
        <td style="padding: 10px; border: 1px solid #ddd;">Повертає значення з верхнього лівого кута діапазону.</td>
      </tr>
      <tr>
        <td style="padding: 10px; border: 1px solid #ddd;"><code>getValues()</code></td>
        <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Повністю</td>
        <td style="padding: 10px; border: 1px solid #ddd;">Повертає матрицю зі значенням діапазону.</td>
      </tr>
      <tr>
        <td style="padding: 10px; border: 1px solid #ddd;"><code>setValues()</code></td>
        <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Повністю</td>
        <td style="padding: 10px; border: 1px solid #ddd;">Вставляє або замінює дані у діапазоні з матриці зі значеннями.</td>
      </tr>
  </tbody>
</table>

---

# SpreadsheetsCollection

<table style="width: 100%; border-collapse: collapse; font-family: sans-serif;">
  <thead>
    <tr style="background-color: #f2f2f2; border-bottom: 2px solid #ddd;">
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Метод / Об'єкт</th>
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Статус</th>
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Опис</th>
    </tr>
  </thead>
  <tbody>
      <tr>
        <td style="padding: 10px; border: 1px solid #ddd;"><code>batchUpdate()</code></td>
        <td style="padding: 10px; border: 1px solid #ddd; background-color: #fff9c4; color: #b78103; font-weight: bold; text-align: center;">Обмежено</td>
        <td style="padding: 10px; border: 1px solid #ddd;">Робить оновлення одним великим запитом. Доступно лише deleteSheet.</td>
      </tr>
  </tbody>
</table>

---

## LockService

<table style="width: 100%; border-collapse: collapse; font-family: sans-serif;">
  <thead>
    <tr style="background-color: #f2f2f2; border-bottom: 2px solid #ddd;">
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Метод / Об'єкт</th>
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Статус</th>
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Опис</th>
    </tr>
  </thead>
  <tbody>
      <tr>
        <td style="padding: 10px; border: 1px solid #ddd;"><code>getScriptLock()</code></td>
        <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Повністю</td>
        <td style="padding: 10px; border: 1px solid #ddd;">Повертає об'єкт блокування (Lock).</td>
      </tr>
  </tbody>
</table>

---

## Lock

<table style="width: 100%; border-collapse: collapse; font-family: sans-serif;">
  <thead>
    <tr style="background-color: #f2f2f2; border-bottom: 2px solid #ddd;">
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Метод / Об'єкт</th>
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Статус</th>
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Опис</th>
    </tr>
  </thead>
  <tbody>
      <tr>
        <td style="padding: 10px; border: 1px solid #ddd;"><code>waitLock()</code></td>
        <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Повністю</td>
        <td style="padding: 10px; border: 1px solid #ddd;">Очікує, поки зможе взяти блокування; якщо таймаут мине, викине помилку.</td>
      </tr>
      <tr>
        <td style="padding: 10px; border: 1px solid #ddd;"><code>releaseLock()</code></td>
        <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Повністю</td>
        <td style="padding: 10px; border: 1px solid #ddd;">Відпускає блокування лише у випадку, якщо цей потік брав блокування.</td>
      </tr>
      <tr>
        <td style="padding: 10px; border: 1px solid #ddd;"><code>hasLock()</code></td>
        <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Повністю</td>
        <td style="padding: 10px; border: 1px solid #ddd;">Перевіряє, чи цей потік має блокування.</td>
      </tr>
  </tbody>
</table>

---

## PropertiesService & Properties

<table style="width: 100%; border-collapse: collapse; font-family: sans-serif;">
  <thead>
    <tr style="background-color: #f2f2f2; border-bottom: 2px solid #ddd;">
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Метод</th>
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Статус</th>
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Опис</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>getScriptProperties()</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Повністю</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Реалізовано за патерном Singleton. Повертає глобальний екземпляр сховища для поточного процесу.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>getProperty(key)</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Повністю</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Здійснює точковий пошук значення в MySQL за індексованим первинним ключем. Повертає <code>null</code>, якщо запис відсутній.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>setProperty(key, value)</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Повністю</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Атомарний UPSERT-запит (<code>ON DUPLICATE KEY UPDATE</code>). Забезпечує збереження та оновлення даних за один цикл. Підтримує ланцюжкові виклики (chaining).</td>
    </tr>
  </tbody>
</table>

---

## ContentService & TextOutput

<table style="width: 100%; border-collapse: collapse; font-family: sans-serif;">
  <thead>
    <tr style="background-color: #f2f2f2; border-bottom: 2px solid #ddd;">
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Метод / Властивість</th>
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Статус</th>
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Опис</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>createTextOutput(content)</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Повністю</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Створює повноцінний об'єкт-контейнер текстових відповідей <code>TextOutput</code> для Webhook-запитів.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>MimeType</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Повністю</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Підтримка оригінальної типізації даних: <code>CSV</code>, <code>ICAL</code>, <code>JAVASCRIPT</code>, <code>JSON</code>, <code>TEXT</code>, <code>VCARD</code>.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>getContent()</code> / <code>setContent()</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Повністю</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Отримання та перезапис текстового контенту відповіді. Метод встановлення підтримує chaining.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>getMimeType()</code> / <code>setMimeType()</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Повністю</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Збереження та валідація форматів вихідних файлів відповідно до переліку <code>MimeType</code>.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>append(content)</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Повністю</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Синхронно дописує вказаний текст у кінець існуючого буфера контенту.</td>
    </tr>
  </tbody>
</table>

---

## Browser

<table style="width: 100%; border-collapse: collapse; font-family: sans-serif;">
  <thead>
    <tr style="background-color: #f2f2f2; border-bottom: 2px solid #ddd;">
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Метод / Властивість</th>
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Статус</th>
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Опис</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>Buttons</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Повністю</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Прокидає нативний набір констант для кнопок діалогових вікон (<code>ButtonSet</code>): OK, YES_NO тощо.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>msgBox()</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #ffcccc; color: #cc0000; font-weight: bold; text-align: center;">Ні</td>
      <td style="padding: 10px; border: 1px solid #ddd;"><b>Не підтримується.</b> Генерує фатальну помилку через роботу емулятора в non-UI оточенні.</td>
    </tr>
  </tbody>
</table>

---

## Детальний опис обмежень

### `UrlFetchApp.fetch`

Емуляція реалізована через бібліотеку `sync-fetch` для імітації синхронної поведінки GAS (без `async/await`).

* **Заголовки**: Усі ключі (Headers) автоматично конвертуються у нижній регістр (lowercase) для відповідності стандарту Apps Script.
* **Payload**: Підтримує типи `String`, `Number[]`, `Blob` та `Object` (автоматично конвертується у `form-urlencoded`, якщо не вказано інший JSON заголовок).
* **SSL**: Параметр `validateHttpsCertificates` типізовано, проте за замовчуванням використовуються налаштування безпеки Node.js.

### `computeDigest`

* **Підтримуються**: `MD5`, `SHA_1`, `SHA_256`, `SHA_384`, `SHA_512`.
* **Відсутня підтримка**: Алгоритм `MD2` заблоковано, оскільки він вважається застарілим.

### `formatDate`

Емуляція базується на `Intl.DateTimeFormat`:
* **Токени**: `yyyy`, `yy`, `MMMM`, `MMM`, `MM`, `M`, `dd`, `d`, `HH`, `H`, `hh`, `h`, `mm`, `ss`, `a`.
* **Обмеження**: Не підтримуються складні токени (тижні `w`, мілісекунди `S`) та екранування тексту лапками.

### `Properties.setProperty`

* **MySQL Синтаксис**: На відміну від стандартних послідовних запитів перевірки, використовує швидку атомарну конструкцію бази даних `VALUES(property_values)`. Назви колонок повністю захищені від зарезервованих слів SQL зворотними лапками (backticks).