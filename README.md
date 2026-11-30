# Google Apps Script Runtime Emulator & Edge Gateway

[![Українська](https://img.shields.io/badge/lang-Українська-blue.svg)](./README.uk.md)

A hybrid Google Apps Script (GAS) runtime environment built with Node.js / TypeScript. The project combines local synchronous API emulation, bidirectional synchronization between Google Sheets and MySQL, and Cloudflare integration for webhook routing.

## Tech Stack

- **Language & Runtime:** TypeScript, Node.js (ESM), Node.js `vm` sandbox
- **Build & Tooling:** `tsup`, `tsx`, `tsc-alias`, `cpx`
- **Database & Cloud APIs:** MySQL (`mysql2`), Google Sheets API (`googleapis`)
- **Synchronous Emulation:** `synckit`, `sync-fetch`
- **Edge Routing:** Cloudflare Workers, Cloudflare Tunnel, `wrangler`
- **Testing:** Jest (`ts-jest`), Vitest (`@cloudflare/vitest-pool-workers`)

## Problem and Solution

The official Google Apps Script cloud environment enforces strict constraints: execution time limits, capped API request quotas, and no convenient local testing or debugging workflow.

## Detailed Problem Breakdown

The Google Apps Script cloud environment introduces several friction points for development:
- **No Local Testing or CI/CD:** Code has to be deployed to Google's cloud on every build, slowing down iteration.
- **Strict Execution Limits:** Google enforces quotas on script execution, runtime duration, and invocation counts.
- **Slow Execution:** The runtime experiences a **Cold Start** taking 10–15 seconds before the first run, while subsequent calls—even lightweight ones—take 3–7 seconds on average.

### Solutions
1. **Local Development & Debugging:** Allows running, testing, and debugging GAS scripts locally via Node.js without constant deployments to Google.
2. **Synchronous GAS API Emulation:** Reproduces GAS's synchronous execution behavior (e.g., `UrlFetchApp.fetch`, `CacheService`, `PropertiesService`) without requiring scripts to be rewritten with `async/await`.
3. **Local Database Backing:** The `SpreadsheetApp` module routes spreadsheet operations to a local MySQL database with transaction support, delivering instant responses and avoiding Google Sheets API rate limits.
4. **Sandboxed Execution:** Supports running Google Script (JavaScript) code inside a Node.js `vm` sandbox so external script logic can execute safely in a local environment.
5. **Hybrid Routing (Cloudflare Tunnel):**
  - When the local PC is online, a Cloudflare Worker routes incoming `Webhook` requests to the local Node.js runtime.
  - This bypasses GAS cloud limits and processes data locally with much lower latency than the GAS environment.
6. **Bidirectional Synchronization (Google Sheets <-> MySQL):**
  - Day-to-day operations run against a local MySQL database for low-latency responses.
  - Changes are synchronized with real Google Spreadsheets in the background via the `Google Sheets API`.

### How It Works — Example Workflow:
* **When PC is Online:** Cloudflare tunnels incoming Telegram webhook requests directly to the local Node.js server. The bot responds **immediately**, while data is persisted to the local database and queued for background updates via the `Google Sheets API`.
* **When PC is Offline:** Requests are automatically handled by the Google Apps Script cloud deployment. The bot keeps running 24/7 using synchronized Google Sheets data as its backing store.
* **Bidirectional Sync:** Data stays synchronized between MySQL and Google Sheets, keeping bot state consistent across both environments.

---
## Architecture Diagram
![Architecture Diagram](./assets/GAS.Emulator.drawio.png)

# Method Support Status

Below is a compatibility table mapping implemented methods to the original Google Apps Script API.

## WebApps

<table style="width: 100%; border-collapse: collapse; font-family: sans-serif;">
  <thead>
    <tr style="background-color: #f2f2f2; border-bottom: 2px solid #ddd;">
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Method</th>
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Status</th>
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>doPost</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Full</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Behaves similarly to the Google Apps Script <code>doPost</code> handler function.</td>
    </tr>
  </tbody>
</table>

## Utilities

<table style="width: 100%; border-collapse: collapse; font-family: sans-serif;">
  <thead>
    <tr style="background-color: #f2f2f2; border-bottom: 2px solid #ddd;">
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Method</th>
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Status</th>
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>computeDigest</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #fff9c4; color: #856404; font-weight: bold; text-align: center;">Partial</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Supports core algorithms (MD5, SHA-1, SHA-256, etc.). <strong>Does not support MD2</strong>.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>base64Encode</code> / <code>Decode</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Full</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Full support accounting for <code>Charset</code> and signed bytes (<code>Int8Array</code>).</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>base64EncodeWebSafe</code> / <code>DecodeWebSafe</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Full</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Standard-compliant handling of <code>-</code> and <code>_</code> characters.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>getUuid</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Full</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Uses native <code>crypto.randomUUID()</code>.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>formatDate</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #fff9c4; color: #856404; font-weight: bold; text-align: center;">Partial</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Supports core tokens only. Does not support quote escaping.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>parseDate</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #fff9c4; color: #856404; font-weight: bold; text-align: center;">Partial</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Supports core parsing tokens via regular expressions. Does not support single-quote character escaping.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>newBlob</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Full</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Implements all overloads for strings and byte arrays.</td>
    </tr>
  </tbody>
</table>

---

## UrlFetchApp

<table style="width: 100%; border-collapse: collapse; font-family: sans-serif;">
  <thead>
    <tr style="background-color: #f2f2f2; border-bottom: 2px solid #ddd;">
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Method</th>
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Status</th>
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>fetch(url, params)</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Full</td>
      <td style="padding: 10px; border: 1px solid #ddd;"><b>Synchronous call.</b> Supports lowercasing headers and automatic <code>payload</code> handling.</td>
    </tr>
  </tbody>
</table>

---

## Blob & HTTPResponse

<table style="width: 100%; border-collapse: collapse; font-family: sans-serif;">
  <thead>
    <tr style="background-color: #f2f2f2; border-bottom: 2px solid #ddd;">
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Method</th>
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Status</th>
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>getHeaders()</code> / <code>getAllHeaders()</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Full</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Emulates lowercase header keys. <code>getAllHeaders</code> supports value arrays.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>getContentText()</code> / <code>getContent()</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Full</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Synchronously retrieves response data as a string or signed byte array (Int8).</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>getAs(type)</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #fff9c4; color: #856404; font-weight: bold; text-align: center;">Partial</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Changes MIME type. Content conversion (e.g., Google Doc -> PDF) is not supported.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>isGoogleType()</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #ffcccc; color: #cc0000; font-weight: bold; text-align: center;">No</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Always returns <code>false</code>.</td>
    </tr>
  </tbody>
</table>

---

## CacheService & Cache

<table style="width: 100%; border-collapse: collapse; font-family: sans-serif;">
  <thead>
    <tr style="background-color: #f2f2f2; border-bottom: 2px solid #ddd;">
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Method</th>
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Status</th>
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>getScriptCache()</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Full</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Returns a cache instance implemented as a Singleton within the emulator's lifecycle.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>get(key)</code> / <code>getAll(keys)</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Full</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Synchronous value retrieval. Automatically returns <code>null</code> once <code>expirationInSeconds</code> has elapsed.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>put(key, value, expirationInSeconds)</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Full</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Enforces limits: key up to 250 chars, value up to 100KB. Caps storage at 1,000 entries with expiration eviction.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>putAll(values, expirationInSeconds)</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Full</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Bulk write of a key-value map with per-entry validation.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>remove(key)</code> / <code>removeAll(keys)</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Full</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Removes one or multiple entries from the store.</td>
    </tr>
  </tbody>
</table>

---

## SpreadsheetApp

<table style="width: 100%; border-collapse: collapse; font-family: sans-serif;">
  <thead>
    <tr style="background-color: #f2f2f2; border-bottom: 2px solid #ddd;">
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Method / Object</th>
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Status</th>
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>openById(id)</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Full</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Checks spreadsheet existence via a synchronous MySQL query. Caches resolved instances in an internal <code>Map</code>.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>getActive()</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Full</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Returns the active spreadsheet based on the ID configured in <code>config.json</code>.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>flush()</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Full</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Acts as a safe no-op since write operations are applied to the database immediately.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>getUi()</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #ffcccc; color: #cc0000; font-weight: bold; text-align: center;">No</td>
      <td style="padding: 10px; border: 1px solid #ddd;"><b>Not supported.</b> Always throws an error because the emulator runs in a headless environment.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>Menu</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #ffcccc; color: #cc0000; font-weight: bold; text-align: center;">No</td>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>addItem</code> and <code>addToUi</code> throw runtime errors; UI elements are ignored.</td>
    </tr>
  </tbody>
</table>

---

## Spreadsheet

<table style="width: 100%; border-collapse: collapse; font-family: sans-serif;">
  <thead>
    <tr style="background-color: #f2f2f2; border-bottom: 2px solid #ddd;">
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Method / Object</th>
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Status</th>
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>getId()</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Full</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Returns the spreadsheet string ID matching the original Google Spreadsheet ID.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>getSheetByName(name)</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Full</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Initializes the sheet cache if not yet loaded and performs an in-memory <code>Map</code> lookup by name.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>getSheetById(id)</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #fff9c4; color: #b78103; font-weight: bold; text-align: center;">Limited</td>
      <td style="padding: 10px; border: 1px solid #ddd;"><b>Works locally.</b> Looks up a sheet by ID in the <code>Map</code>. <i>Note:</i> sheets created via <code>insertSheet</code> receive a random ID.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>getSheets()</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Full</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Returns all sheets in the spreadsheet sorted by their display index.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>insertSheet(...)</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Full</td>
      <td style="padding: 10px; border: 1px solid #ddd;">
        Implements all 8 GAS overloads. Creates a new sheet and shifts existing sheet indices accordingly.
      </td>
    </tr>
  </tbody>
</table>

---

## Sheet

<table style="width: 100%; border-collapse: collapse; font-family: sans-serif;">
  <thead>
    <tr style="background-color: #f2f2f2; border-bottom: 2px solid #ddd;">
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Method / Object</th>
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Status</th>
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>getName()</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Full</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Returns the sheet name.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>getSheetName()</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Full</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Returns the sheet name.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>getParent()</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Full</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Returns the parent <code>Spreadsheet</code> instance.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>getSheetId()</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #fff9c4; color: #b78103; font-weight: bold; text-align: center;">Limited</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Returns the sheet ID. <b>Note:</b> Newly created sheets receive an internal emulator ID and are not synchronized with external services.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>getIndex()</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Full</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Returns the sheet's position index within the spreadsheet.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>appendRow()</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Full</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Appends a row of data to the end of the sheet.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>getLastRow()</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Full</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Returns the index of the last row containing data.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>getLastColumn()</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Full</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Returns the index of the last column containing data.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>deleteColumn()</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Full</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Deletes the specified column(s) and shifts columns to the right leftward. Fully transactional.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>deleteRows()</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Full</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Deletes the specified row(s) and shifts rows below upward. Fully transactional.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>clearContents()</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Full</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Clears all contents from the sheet.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>insertColumns()</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Full</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Shifts columns starting at the given index to the right. Because empty cells are not stored as separate rows in the database, the emulator shifts column indices right.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>getRange()</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Full</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Returns a <code>Range</code> within the sheet.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>moveColumns()</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Full</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Moves columns to a new target index.</td>
    </tr>
  </tbody>
</table>

---

## Range

<table style="width: 100%; border-collapse: collapse; font-family: sans-serif;">
  <thead>
    <tr style="background-color: #f2f2f2; border-bottom: 2px solid #ddd;">
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Method / Object</th>
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Status</th>
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Description</th>
    </tr>
  </thead>
  <tbody>
      <tr>
        <td style="padding: 10px; border: 1px solid #ddd;"><code>getColumn()</code></td>
        <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Full</td>
        <td style="padding: 10px; border: 1px solid #ddd;">Returns the starting column index for the range.</td>
      </tr>
      <tr>
        <td style="padding: 10px; border: 1px solid #ddd;"><code>getRow()</code></td>
        <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Full</td>
        <td style="padding: 10px; border: 1px solid #ddd;">Returns the starting row index for the range.</td>
      </tr>
      <tr>
        <td style="padding: 10px; border: 1px solid #ddd;"><code>getNumRows()</code></td>
        <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Full</td>
        <td style="padding: 10px; border: 1px solid #ddd;">Returns the number of rows in the range.</td>
      </tr>
      <tr>
        <td style="padding: 10px; border: 1px solid #ddd;"><code>getNumColumns()</code></td>
        <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Full</td>
        <td style="padding: 10px; border: 1px solid #ddd;">Returns the number of columns in the range.</td>
      </tr>
      <tr>
        <td style="padding: 10px; border: 1px solid #ddd;"><code>getSheet()</code></td>
        <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Full</td>
        <td style="padding: 10px; border: 1px solid #ddd;">Returns the <code>Sheet</code> this range belongs to.</td>
      </tr>
      <tr>
        <td style="padding: 10px; border: 1px solid #ddd;"><code>getValue()</code></td>
        <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Full</td>
        <td style="padding: 10px; border: 1px solid #ddd;">Returns the value of the top-left cell in the range.</td>
      </tr>
      <tr>
        <td style="padding: 10px; border: 1px solid #ddd;"><code>getValues()</code></td>
        <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Full</td>
        <td style="padding: 10px; border: 1px solid #ddd;">Returns a 2D array of values for the range.</td>
      </tr>
      <tr>
        <td style="padding: 10px; border: 1px solid #ddd;"><code>setValues()</code></td>
        <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Full</td>
        <td style="padding: 10px; border: 1px solid #ddd;">Writes or replaces values in the range from a 2D matrix.</td>
      </tr>
  </tbody>
</table>

---

# SpreadsheetsCollection

<table style="width: 100%; border-collapse: collapse; font-family: sans-serif;">
  <thead>
    <tr style="background-color: #f2f2f2; border-bottom: 2px solid #ddd;">
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Method / Object</th>
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Status</th>
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Description</th>
    </tr>
  </thead>
  <tbody>
      <tr>
        <td style="padding: 10px; border: 1px solid #ddd;"><code>batchUpdate()</code></td>
        <td style="padding: 10px; border: 1px solid #ddd; background-color: #fff9c4; color: #b78103; font-weight: bold; text-align: center;">Limited</td>
        <td style="padding: 10px; border: 1px solid #ddd;">Applies updates in a single batch request. Only <code>deleteSheet</code> is supported.</td>
      </tr>
  </tbody>
</table>

---

## LockService

<table style="width: 100%; border-collapse: collapse; font-family: sans-serif;">
  <thead>
    <tr style="background-color: #f2f2f2; border-bottom: 2px solid #ddd;">
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Method / Object</th>
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Status</th>
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Description</th>
    </tr>
  </thead>
  <tbody>
      <tr>
        <td style="padding: 10px; border: 1px solid #ddd;"><code>getScriptLock()</code></td>
        <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Full</td>
        <td style="padding: 10px; border: 1px solid #ddd;">Returns a <code>Lock</code> instance.</td>
      </tr>
  </tbody>
</table>

---

## Lock

<table style="width: 100%; border-collapse: collapse; font-family: sans-serif;">
  <thead>
    <tr style="background-color: #f2f2f2; border-bottom: 2px solid #ddd;">
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Method / Object</th>
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Status</th>
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Description</th>
    </tr>
  </thead>
  <tbody>
      <tr>
        <td style="padding: 10px; border: 1px solid #ddd;"><code>waitLock()</code></td>
        <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Full</td>
        <td style="padding: 10px; border: 1px solid #ddd;">Waits to acquire the lock and throws an error if the timeout expires.</td>
      </tr>
      <tr>
        <td style="padding: 10px; border: 1px solid #ddd;"><code>releaseLock()</code></td>
        <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Full</td>
        <td style="padding: 10px; border: 1px solid #ddd;">Releases the lock only if it was acquired by the current execution flow.</td>
      </tr>
      <tr>
        <td style="padding: 10px; border: 1px solid #ddd;"><code>hasLock()</code></td>
        <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Full</td>
        <td style="padding: 10px; border: 1px solid #ddd;">Checks whether the current execution flow holds the lock.</td>
      </tr>
  </tbody>
</table>

---

## PropertiesService & Properties

<table style="width: 100%; border-collapse: collapse; font-family: sans-serif;">
  <thead>
    <tr style="background-color: #f2f2f2; border-bottom: 2px solid #ddd;">
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Method</th>
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Status</th>
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>getScriptProperties()</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Full</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Implemented as a Singleton. Returns the global properties store for the current process.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>getProperty(key)</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Full</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Performs a point lookup in MySQL by indexed primary key. Returns <code>null</code> if not found.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>setProperty(key, value)</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Full</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Atomic UPSERT query (<code>ON DUPLICATE KEY UPDATE</code>). Inserts or updates in a single cycle and supports chaining.</td>
    </tr>
  </tbody>
</table>

---

## ContentService & TextOutput

<table style="width: 100%; border-collapse: collapse; font-family: sans-serif;">
  <thead>
    <tr style="background-color: #f2f2f2; border-bottom: 2px solid #ddd;">
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Method / Property</th>
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Status</th>
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>createTextOutput(content)</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Full</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Creates a <code>TextOutput</code> response container for webhook handlers.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>MimeType</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Full</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Supports original MIME types: <code>CSV</code>, <code>ICAL</code>, <code>JAVASCRIPT</code>, <code>JSON</code>, <code>TEXT</code>, <code>VCARD</code>.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>getContent()</code> / <code>setContent()</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Full</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Gets or overwrites response text content. Setter supports chaining.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>getMimeType()</code> / <code>setMimeType()</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Full</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Stores and validates output formats against the <code>MimeType</code> enum.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>append(content)</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Full</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Synchronously appends text to the end of the content buffer.</td>
    </tr>
  </tbody>
</table>

---

## Browser

<table style="width: 100%; border-collapse: collapse; font-family: sans-serif;">
  <thead>
    <tr style="background-color: #f2f2f2; border-bottom: 2px solid #ddd;">
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Method / Property</th>
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Status</th>
      <th style="padding: 12px; text-align: left; border: 1px solid #ddd;">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>Buttons</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #c8e6c9; color: #256029; font-weight: bold; text-align: center;">Full</td>
      <td style="padding: 10px; border: 1px solid #ddd;">Exposes dialog button constants (<code>ButtonSet</code>): OK, YES_NO, etc.</td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #ddd;"><code>msgBox()</code></td>
      <td style="padding: 10px; border: 1px solid #ddd; background-color: #ffcccc; color: #cc0000; font-weight: bold; text-align: center;">No</td>
      <td style="padding: 10px; border: 1px solid #ddd;"><b>Not supported.</b> Throws a fatal error because the emulator runs in a non-UI environment.</td>
    </tr>
  </tbody>
</table>

---

## Detailed Limitations

### `UrlFetchApp.fetch`

Emulated via `sync-fetch` to mirror GAS's synchronous execution model without `async/await`.

* **Headers**: All header keys are normalized to lowercase to match Apps Script behavior.
* **Payload**: Supports `String`, `Number[]`, `Blob`, and `Object` (automatically encoded as `form-urlencoded` unless a JSON header is specified).
* **SSL**: `validateHttpsCertificates` is typed, though Node.js default TLS security settings apply.

### `computeDigest`

* **Supported**: `MD5`, `SHA_1`, `SHA_256`, `SHA_384`, `SHA_512`.
* **Unsupported**: `MD2` is disabled as a legacy/deprecated algorithm.

### `formatDate`

Built on top of `Intl.DateTimeFormat`:
* **Tokens**: `yyyy`, `yy`, `MMMM`, `MMM`, `MM`, `M`, `dd`, `d`, `HH`, `H`, `hh`, `h`, `mm`, `ss`, `a`.
* **Limitations**: Complex tokens (such as week `w` or milliseconds `S`) and quoted text escaping are not supported.

### `Properties.setProperty`

* **MySQL Syntax**: Instead of sequential check-then-write queries, it uses an atomic `VALUES(property_values)` upsert statement with column names wrapped in backticks to avoid SQL reserved-word collisions.