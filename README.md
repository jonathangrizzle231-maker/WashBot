# WashBot Personal

**Version:** 0.4.0-simulation  
**Target:** dedicated Samsung Galaxy A15, Android (the app source requires Android 8.0 or later)

This is a local-first customer directory and **simulation**, not a live SMS sender. No SIM, carrier subscription, API key, third-party account, or internet access is necessary to run it. The four gateway names in Settings are simulated choices, not working integrations.

You may import genuine US/NANP customer records into a local directory on your own private device. Real numbers cannot receive even a simulated campaign or engagement event. Only fictional numbers in the reserved `202-555-0100` through `202-555-0199` range can participate in campaign simulations.

## Start on your Android phone (no computer required)

1. Download `WashBot-Personal-Simulation.html`, supplied alongside the `WashBot-Personal-Android-Source.zip` source package.
2. In **My Files → Downloads**, select the HTML file and choose a browser that supports running local HTML and JavaScript.
3. Look for the **WashBot Personal / Simulation** header.
4. If your browser blocks local HTML, shows source text, or does not allow local storage or local file selection, try another browser or use the compiled Android-app option below. This is dependent on the installed browser and Android version. An HTML file is not an APK and is not an installed native app.
5. Begin with fictional sample data. Do not enter actual customer information on a shared browser or demonstration device. Import your legitimate customer list only if you intentionally choose to keep local records on your secured personal device.

## Import your spreadsheet

1. Open **People → Import Excel or CSV contacts**.
2. Select **Choose spreadsheet (.xlsx or .csv)**, then use your phone's local file picker to select the downloaded file. No spreadsheet is uploaded to a server. Convert older `.xls` files to `.xlsx` or CSV first.
3. Select the workbook sheet if there is more than one. The first non-empty row is the header; the remaining rows are contact records.
4. Review the suggested column mapping and change each field to the correct header. Mapping a phone-number column is required. Name, state, city, verification and consent fields may be mapped separately. Use two-letter US state codes and city names. Neighborhood, ZIP, time zone, date and time columns are ignored; the original spreadsheet is never modified.
5. Preview up to the first five mapped rows. Verify the worksheet and column choices before proceeding.
6. If you have already verified ownership of all the phone numbers in the selected sheet, check the attestation. **This only records your claim about phone ownership; it does not verify those numbers or grant marketing permission.** Do not check it otherwise. Individual verification fields may also be mapped.
7. A record is marked as consenting to marketing only if that row supplies its own affirmative consent flag (for example YES), consent source and exact consent wording. Do not fabricate any of those values. A customer list alone does not grant consent. This is a recorded declaration, not independently verified evidence or authorization to send live messages. Keep the original consent date and proof separately in your secure records; they are not imported into the phone directory.
8. Tap **Import mapped contacts**. Review the imported/skipped totals and row errors. Duplicate numbers keep their existing records; the suppression list still applies. Imported real records remain directory-only and are excluded from simulations regardless of their recorded verification/consent status.

### Supported files and limits

- `.xlsx` Excel workbooks and `.csv` text files, up to 5 MB per file.
- Up to 20 workbook worksheets, 5,000 data rows plus a header per sheet, and 100 spreadsheet columns. Large cells and excessively expanded workbook data are rejected.
- Older `.xls` files are unsupported. Save a copy as `.xlsx` or CSV.
- XLSX formulas are not evaluated and formula cells are ignored; use actual values instead. Spreadsheet macros and external workbook links are not executed.
- Import reduces duplicate telephone formats to a standard `+1` US/NANP-style form. This is a format check, not a carrier lookup or confirmation that the line is real, belongs to the listed customer, or is eligible to receive any message.

### Suggested sample CSV (fictional test numbers only)

```csv
name,phone,state,city,verified,consent,consentsource,consentwording
Chris Demo,202-555-0108,FL,Orlando,YES,YES,Fictional demo form,"Simulation only: promotional texts; STOP to opt out"
Pat Demo,202-555-0109,TN,Nashville,NO,NO,,
```

These rows are fictional examples only. Actual customer consent and ownership assertions must come from the real records, not a demo template. The app records flags only; it does not independently verify them or establish eligibility for future live use.

## Quick offline walkthrough

- **Home:** view the summary; load fictional sample contacts to begin.
- **People:** add fictional demo subscribers, simulate consent and phone ownership, or import local directory records as explained above. A STOP/opt-out action excludes the contact, including imported real records, from subsequent previews.
- **Send:** select a state (all 50 plus DC), optionally narrow by city, draft a message with STOP instructions, and preview. You no longer enter or see a date or time. The simulator chooses a safe daytime point internally and uses a conservative intersection of possible time zones for the selected state to enforce its fictional daytime window. Review eligible/excluded contacts and approximate SMS segment count before a simulated send. Only the reserved fictional numbers can be eligible.
- **Bookings:** inspect simulated booking requests without date or time fields. Use fictional-contact events (delivered, click, reply or booked) to exercise the engagement tiers; a booking ranks above an engagement, which ranks above a delivery. These are mock events, not evidence of real SMS activity.
- **Settings:** change the business name and select SMS Gate, TextBee, httpSMS or MsgGo as the mock gateway. There is no fixed two-per-30-day limit for distinct fictional campaigns in this simulator. Duplicate campaign IDs, STOP suppression and all other existing eligibility checks still apply. This does not authorize any change to existing recorded consent terms or permit live messaging. Settings also has a reset that deletes all local contacts, history, consent and suppression records. Use only when intentional.

## Changes to previously saved records

When this version loads existing local app records, it automatically removes obsolete neighborhood/area, ZIP, time-zone, imported consent date, contact creation/suppression date fields and booking dates/times; it saves the minimized records back to the local store. User-facing date/time fields and displays are removed. Internal operational timestamps for messages/events and a local consent-recording timestamp remain for audit and engagement-recency/ranking logic. No new date/time inputs are added. The privacy migration leaves existing recorded consent wording unmodified. That internal recording timestamp is not the original date of consent.

This migration only affects records loaded into this version of the application. It does not edit an original Excel/CSV file, old saved file copies or an older browser/app storage location that the new version does not load. Keep original dated proof of consent separately and securely if you need it later; no independent consent or phone verification is performed in the simulator.

## Local storage and privacy

The app does not encrypt records itself. Lock your phone with a secure PIN/password, keep the operating system updated, and retain only necessary records. Avoid shared phones and browsers. When available, browser/WebView local storage remembers records in that browser/app; it is not a production database. Browser settings, private browsing, app removal, file relocation, storage quotas or simulator reset can erase or prevent saving records. There is no cloud sync, backup, or recovery feature. Do not upload source-contact spreadsheets or local customer information with the project to GitHub, and do not share screenshots of real numbers.

## Optional: Build and install the Android app

The ZIP includes an Android Gradle project with the same interface inside a local WebView, including native local document-picker source for Android spreadsheet selection. The manifest does **not** request SEND_SMS, RECEIVE_SMS or INTERNET permissions; it cannot send or receive real SMS or upload the spreadsheet. An APK has not been compiled in the delivery environment because the Android SDK is unavailable. Neither the APK nor the native document picker has been installed/tested on a physical Galaxy A15.

### Option A — GitHub Actions (optional cloud build)

This requires a GitHub account and internet access for building, not for running the simulator.

1. Extract the source ZIP. Create a new preferably private GitHub repository and upload the contents of the project root, including the hidden `.github` folder. Do not upload real customer spreadsheets, customer information, passwords or credentials.
2. In the repository, open **Actions → Build Android simulation APK → Run workflow**. The included workflow installs Android SDK 35 tooling, runs the core tests, and attempts a debug APK build.
3. If the workflow succeeds, open the workflow run and download the artifact named **WashBot-Personal-Simulation-APK**. Extract the artifact to obtain the debug APK.
4. Transfer/download the APK to your phone. Open it in My Files and, if prompted, temporarily allow installation from that specific trusted source. Install only the build from your own repository; disable the unknown-app permission afterward.
5. Launch **WashBot Personal**. If you encounter a build or install error, stop and retain the details for troubleshooting.

GitHub Actions availability/quotas and Android SDK dependencies are external and may change; this workflow has not been run in the current environment.

### Option B — Android Studio (requires a computer for building only)

1. Install Android Studio, Android SDK platform 35 and build tools 35.0.0.
2. Extract the source and open the project folder containing `settings.gradle`. Use Java 17 and a compatible Gradle 8.11.1 distribution.
3. Allow Gradle sync and resolve any reported SDK dependency issues.
4. Build the debug variant via Android Studio or run `gradle :app:assembleDebug` from the project root (with Gradle installed).
5. The expected output is `app/build/outputs/apk/debug/app-debug.apk` if compilation succeeds. Install only your own trusted build. The installed app is Android-only and does not need your computer running.

## Tests

From the project root, with Node.js installed:

```sh
node --test tests/*.test.cjs
```

All 23 v0.4 automated tests passed (16 core regressions and 7 parser fixture tests). The revised tests include four distinct fictional campaigns with repeated-ID and STOP checks; a separate direct engine exercise succeeded with five distinct fictional campaigns. Core coverage includes consent/verification separation and verification-only flag rejection, state/city matching, suppression persistence, daytime checks including Florida multi-zone overlap, removal of the former two-per-30-day cap, event tiers, stale previews, duplicate detection, imported real-record restrictions and privacy migration of legacy record fields. The XLSX/CSV parser fixture checks passed for multiple sheets, shared strings, inline strings, numeric/Boolean and sparse cells, invalid-format rejection and skipped formula cells. A separate DOM-stub smoke check in the previous release confirmed the local file-input event, multi-sheet mapping preview and duplicate action. These checks do not replace real browser rendering, native Android file-picker or physical-device testing; real browser and phone were unavailable. No real SMS was sent.

## What is intentionally not implemented yet

- No live SIM connection, SMS sending/receiving permissions, actual gateway API adapter or background gateway service.
- The direct upstream Git source fetch failed certificate verification, and the four messaging-project codebases were not merged into this version. See [SOURCES.md](SOURCES.md) for reviewed upstream projects, the locally vendored XML parser and applicable license.
- No public opt-in form, QR code pointing at a live customer registration page, public booking form, real delivery receipts, phone ownership verification, real website/link tracking, or live reply handling.
- No carrier/SIM selected. Carrier permission for automated commercial messaging, number eligibility, data plan charges and jurisdiction-specific rules have not been verified. Open-source software and unlimited texting plans do not establish permission.
- Nationwide state selection is for simulation only. It does not mean all states are approved for marketing.
- No production database, app-level encryption/key management, automatic backup/restore or verified live security controls. Local consent and verification declarations are not independently authenticated; original dated proof must be retained outside this simulator, and they confer no live messaging authorization.

## Next checkpoint

Confirm the simulator opens on your Galaxy A15, Excel/CSV selection and fictional consent/campaign/STOP walkthrough work, and real imported records are excluded from simulations. Choose your intended SIM/carrier and plan. A live version needs carrier authorization for intended automated opt-in business messaging, a state-specific compliance review, a license-compatible implementation, and actual consent/suppression handling. Any future authorized live messaging must respect the customer’s actual consent terms (including any frequency promises), carrier requirements and applicable law. Removing the simulation cap does not alter those obligations. Only after those prerequisites and a separate live build are verified should testing use your own number. Never use bought, scraped or generated customer numbers.

See [CHANGELOG.md](CHANGELOG.md) for the decisions and delivery status.
