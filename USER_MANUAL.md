# Business Book User Manual

Business Book is a simple money book for a small business. It records sales, purchases, expenses, payments and receipts, and shows totals, balances and overdue amounts. It runs in a web browser, and the data is kept in one encrypted file that you share through Google Drive.

**Current version: 4.2.3**

---

## Quick start

1. Open the app address in Chrome or Edge.
2. The owner starts a new book (section 3) or chooses the existing `business_book.json` file.
3. Log in with your username and password.
4. Record entries with **New entry**, and look at the figures on **Summary**.
5. Click **Log out** when you finish, especially on a shared computer.

## 1. What you need

- A Google Drive folder that everyone who needs the data can open. For example, `Business Book` in your Drive.
- Chrome or Edge on a computer for the owner's work. Chrome on Android for viewing and quick updates.
- The app address (the GitHub Pages link for this repository). `**https://the-kasheez.github.io/business-book/**`


---

## 2. Important rules

1. **Keep your password safe.** Passwords are not stored anywhere. If the only Owner forgets the password, nobody can open the data.
2. **Keep at least two Owner logins.**
3. **Only one device should make changes at a time.** Two devices changing the file at the same time can overwrite each other's work.
4. **Keep the file in one place.** Your Drive folder is the master copy. Do not keep several copies that people edit separately.

---

## 3. First time: start a new book (owner, on a computer)

1. Open the app address in Chrome or Edge.
2. On the login screen, click **Start a new book**.
3. Enter your name, a username (for example `owner`), and a password. Type the password twice.
4. Click **Create and choose where to save**.
5. In the save window, go to your `Business Book` Drive folder and save the file as `business_book.json`.

After this, changes save automatically.

---

## 4. Daily use

### Logging in
- Open the app address, then enter your username and password.
- The app remembers you on that device until you press **Log out**.
- After a refresh or a restart, you usually go straight in. If the browser asks you to reconnect the file, click **Reconnect file**. This is a browser safety rule and happens once per browser session.

### Recording an entry
1. Click **New entry**.
2. Choose the type from the dropdown, for example **Sale**, **Purchase**, **Expense**, or **Receive from customer**.
3. Fill in the name, the amount and the other fields shown.
4. Click **Save**.

Staff entries are sent for approval. They count in the totals only after an Owner or Manager approves them under **Entries**.

### Checking the figures
- **Summary** shows net sales, purchases, expenses, profit, money in and out, balances, and overdue amounts.
- Use the **Period** box to switch between Today, Week, 28 days, or custom dates.
- **Customers & suppliers** shows what each person owes you or you owe them, with a statement for each.

### Saving and sharing
- **Automatic saving:** each change is saved to the file on your computer's Drive folder shortly after you make it.
- **Sync now:** saves the file again immediately. Use it when you want to be sure.
- **Last updated:** the header shows when the file was last saved.

---

## 5. Using the app on Android

Android cannot save straight into a Drive file, so it works in two steps:

1. **Opening the file:** on the login screen, tap the file box and choose `business_book.json` from Downloads or from Google Drive.
2. **Saving changes:** tap **Download file** (or **Download copy**). The file saves to Downloads. Then, in the Google Drive app, upload it to the `Business Book` folder and choose **Replace**.

Tip: in the Google Drive app, you can tap the file's three dots and choose **Make available offline** to keep a copy on the phone.

---

## 6. Logins and roles

| Role | What they can do |
|---|---|
| **Owner** | Everything: entries, approvals, opening balances, creating and resetting logins, and changing the file |
| **Manager** | Entries, approvals, edits, voids and opening balances. Can change roles of other logins (the Owner is notified). Cannot change Owner logins or create or reset logins |
| **Staff** | Enter sales, purchases and expenses (sent for approval). Sees only their own entries |
| **Viewer** | Read-only: summary, all entries, and customer and supplier statements |

### Creating a login (Owner)
1. Click **Users**.
2. Fill in the name, username, password and role, then click **Create login**.
3. Give the person their username and password. They open the app on their own device and choose the same file.

### Resetting a password (Owner)
1. Click **Users**, then open **Reset a password**.
2. Choose the username, enter a new password, and click **Reset password**.

### Changing your own password
Click **Settings**, then **Change my password**.

---

## 7. Checking for updates

1. Click **Settings**.
2. Click **Check for updates**.
3. If a new version is shown, click **Reload to update**. Your data is kept.

---

## 8. Backups

- Google Drive keeps earlier versions of the file. Right-click `business_book.json` in Drive and choose **Manage versions** to go back to an earlier copy.
- Once a week, make a copy of the file in Drive and add the date to its name, for example `business_book 2027-01-07.json`.

---

## 9. Troubleshooting

| What you see | What to do |
|---|---|
| "Wrong username or password" | Check the spelling, including capital letters. If it still fails, ask an Owner to reset your password. |
| "Could not open that file" | Make sure the file is `business_book.json` (or an older `.bbk` file) and that it came from this app. |
| "Auto-save failed" | Click **Sync now**. If it fails again, check the file is still in your Drive folder and reconnect it. |
| "Not saved, this would break…" | The change would make an earlier entry invalid, for example a payment larger than the amount due. Correct the amount and try again. |
| Greyed-out files on Android | Use the Google Drive app to make the file available offline, then pick it again. |
| The page is blank | Reload the page. If it stays blank, open the app address in Chrome. |

---

## 10. For the Owner: updating the app

Each new version changes two things in the repository: `index.html` and `version.json`.
1. Open the repository on GitHub.
2. Click **Add file → Upload files**, drag in the updated `index.html` and `version.json`, and click **Commit changes**.
3. Wait one to two minutes. The new version is published automatically.
4. Tell users to click **Check for updates** in Settings.

**Planned maintenance notice**
- The notice lives in a separate file called `notice.js`. It is commented out, so nothing shows.
- Before an update: remove the `// ` at the start of the `MAINTENANCE` line, check the times, and upload `notice.js`.
- After the update: put the `// ` back and upload `notice.js` again.

---

## 11. Limits to know

- The app is for a small business. It does not handle stock details, payroll, several currencies, or several branches.
- Tax and depreciation entries show how to record amounts. Confirm the rates and rules with an accountant.
- Anyone with a login can read the data they are allowed to see. Roles control what appears on screen; the file itself is protected by the passwords.
- Changes are shared only when the file is saved to Drive and other devices reopen it.


---

## 12. Words used in this manual

- **Entry:** one record, such as a sale, purchase, expense or payment.
- **Owner, Manager, Staff, Viewer:** the roles that decide what each login can do (section 6).
- **Approve:** an Owner or Manager confirms a Staff entry so it counts in the totals.
- **Void:** cancels an entry while keeping its record.
- **Receivable:** money customers owe you. **Payable:** money you owe suppliers and bills.
- **Ageing:** how long an amount has been overdue.
- **Encrypted file:** the `business_book.json` file. It can't be read without a login password.
- **Download copy:** saves the latest file to Downloads, so you can upload it to Google Drive.
- **Sync now:** saves the file again straight away.
