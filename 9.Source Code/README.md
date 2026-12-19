# AI Loan Eligibility Checker

## Run in IntelliJ IDEA
1. Unzip the file.
2. IntelliJ > File > Open > select the `loan-checker` folder > Trust Project.
3. If asked, set the SDK: File > Project Structure > Project > SDK > JDK 17 or newer
   (IntelliJ can download one from the same menu).
4. Click the green Run button (configuration "Run Loan Checker"),
   or open `src/Server.java` and run `main`.
5. The browser opens at http://localhost:8080 (the console shows the port if 8080 is busy).

All calculations work without any setup. Internet is needed only for fonts, icons, AI and Sheets.

## Turn on Claude AI (optional)
1. Create an API key in the Claude Console (API usage is billed separately).
2. Create a file `api-key.txt` in the `loan-checker` folder and paste the key in it
   (or set the ANTHROPIC_API_KEY environment variable).
3. Stop and run again.

Never upload `api-key.txt` to GitHub (it is already in `.gitignore`).
Without a key the app shows built-in tips.

## Turn on Google Sheets (optional)
1. Create a Google Sheet > Extensions > Apps Script.
2. Paste `google-apps-script/Code.gs` and save.
3. Deploy > New deployment > Web app. Execute as: Me. Who has access: Anyone.
4. Copy the URL into `SHEETS_URL` in `web/js/config.js`.

Use made-up data for demos. The URL is visible in the page, so anyone who has it can add rows.

## Rules
Salary > 30,000, credit score > 700, existing EMI < 20,000, age >= 21.
Eligible amount = salary x 20.
EMI = P x R x (1+R)^N / ((1+R)^N - 1), where R = annual rate / 12 / 100.

## Deploy
The `web` folder can be hosted on GitHub Pages. Calculators and Sheets work there;
Claude AI needs the Java server, so the hosted site shows built-in tips.
