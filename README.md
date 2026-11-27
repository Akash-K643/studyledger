# Study Ledger

A personal study-task timer built with plain HTML, CSS, and JavaScript. It can be hosted as static files; it does not need an API key, backend, or database.

##website
  https://akash-k643.github.io/studyledger/

## Use

Open `index.html` in a modern browser or upload `index.html`, `styles.css`, and `app.js` to your static website host. Add a task, then start its timer. Only one timer runs at a time; starting another task automatically pauses the current one. Pause, resume, and finish actions are recorded with date and time.

The task log and reusable subject choices are stored in the browser's local storage. This means they are private to that browser and do not automatically sync to another device or browser. Choose a subject from the editable subject field or type a new one; custom subjects become reusable options. Use **Export CSV** to back up the log and **Import CSV** to add records from a Study Ledger file. Import merges records by task ID and skips duplicates. New CSV exports include each task's subject, and older Study Ledger CSV exports remain importable with missing subjects labeled **Uncategorized**. **Reset table** clears task records after confirmation but keeps the reusable subject choices.

All event instants are stored as ISO timestamps and displayed using the device's local time zone. The CSV includes each task's subject and full event history in addition to start, end, and elapsed-time columns. The study summary shows the cumulative total, then each subject's total with its individual task names and focused times indented below. It includes all saved task sessions; copying it does not clear anything, and it remains until task records are reset. Its time-of-day label is **Morning** from 2:55 AM through 2:59 PM and **Evening / night** otherwise, using local device time.

## Browser notes

- Use a current browser with JavaScript and local storage enabled.
- The summary-copy button requires clipboard permission and usually a secure context (HTTPS or localhost).
- The page uses Google Fonts when online; the app remains usable if those fonts are unavailable.
