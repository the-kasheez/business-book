# Business Book: User Manual and README

Version 4.4. This manual describes the app as built in v4.4. Section 13 lists what is still planned.

\---

## 1\. What this app is

Business Book is a small accounting, cash, and stock book that runs in a web browser on phones and computers. The app code is hosted on GitHub Pages. Your business data lives in one encrypted file, stored in a shared Google Drive folder.

Key points:

* **The app code contains no data and no keys.** It can be public.
* **The data file is encrypted.** It can only be opened with a login password or the recovery key.
* **Your data stays in your Drive folder**, not on GitHub.
* **Each device opens the file once** (section 4). After that, changes save back to the file automatically on devices that support it.

\---

## 2\. Roles

|Role|Enter entries|Approve entries|Setup (opening stock, counts, overdraft, lock)|Stock and costing: post|Manage logins|View everything|
|-|-|-|-|-|-|-|
|Owner|Yes|Yes|Yes|Yes|Yes|Yes|
|Manager|Yes|Yes|Yes|Yes|No (can change roles, not Owner roles)|Yes|
|Staff|Yes (sent for approval)|No|No|No|No|Own entries only|
|Viewer|No|No|No|No|No|Yes (read-only)|

Notes:

* A Manager's role changes are sent to the Owner as notices.
* At least one Owner must always exist.
* Nobody can change their own role.
* Only Owners can remove a login or create a new recovery key.

\---

## 3\. Getting started (first time, Owner only)

1. Open the app link on a computer (Chrome or Edge is recommended for automatic saving).
2. Choose **Start a new book**.
3. Enter the owner's name, username, and password (twice).
4. Choose where to save the file, for example your Business Book folder in Google Drive.
5. **Recovery key screen:** the app shows a recovery key once. Write it down and keep it offline, not in the Drive folder. See section 9.
6. Keep the password safe. **If the password and the recovery key are both lost, the data cannot be opened.**

After this, the app saves changes automatically.

\---

## 4\. Opening the file on another device

1. Open the app link on the device.
2. Choose **Link my existing file** (or open the file from Drive, on phones that do not allow direct linking).
3. Select `business\_book.json` from your Drive folder.
4. Log in with your username and password.

Phones and some browsers cannot save directly to Drive. On these devices:

* Make changes, then press **Download file** (or **Download copy**).
* Upload the downloaded file back to the same Drive folder, choosing **Replace**.
* Always check the "Last updated" time after replacing the file.

**Warning:** If two devices change the file at the same time, the app blocks a save that would overwrite newer data and asks you to reload.

\---

## 5\. Daily use

### Summary (home)

* Choose a period: today, this week, last 28 days, or custom dates.
* Shows net sales, purchases, expenses, profit, COGS, stock values, cash in and out, balances, and overdue ageing.
* When the Stock \& costing tab is in use, COGS and stock values come from it. Otherwise the older stock-count method is used.
* Profit shows "Not final" only in the older method, until opening and closing counts are recorded.

### New entry

Choose what happened from the list. The form asks only for what that entry needs.

|Group|Examples|
|-|-|
|Sales|Sale, sales return, advance from customer, adjust customer advance, refund customer advance|
|Purchases|Purchase, purchase return, advance to supplier, adjust supplier advance|
|Expenses|Expense or salary, expense refunded, salary advance, cut advance from salary, depreciation|
|Money|Receive from customer, pay supplier, write off bad debt, set off dues, transfer between accounts, owner in or out, loan in or repayment, bank charges, other income, cash count short or excess, buy an asset, security deposits|
|Setup|Opening cash or bank, opening customer or supplier due, stock count, goods taken by owner|

Tips:

* **Paid now:** leave blank for a credit sale or purchase.
* **Against invoice or bill:** links a receipt or payment to a specific invoice. "Oldest first" settles the oldest dues first.
* **Returns:** you must choose the original invoice or bill.
* **Date:** cannot be in the future.
* **Name:** use "Walk-in" for cash customers you do not track.
* **Bill or invoice number:** the app warns if the same number is already used for that name.

### Approvals

* Staff entries show as **Pending** until a Manager or Owner approves them.
* Approve or reject with a reason.

### Edit and void

* Owners and Managers can edit a posted entry or void it with a reason.
* Edits and voids keep the old version in the file's history.
* Entries created from the Stock \& costing tab cannot be edited or voided here. Reverse them in the Stock \& costing tab (section 7).

### Customers and suppliers

* Lists each name, how much they owe you, and how much you owe them.
* **Statement** shows a running balance for one name.
* A minus balance means an advance or credit is being held.

### Entries

* Lists all entries with number, date, type, name, amount, who entered it, and status.
* Staff see only their own entries.

\---

## 6\. Users (Owner and Manager)

* **Logins in this file:** shows everyone who can open the file, with their role.
* **Create login (Owner):** enter name, username, password, and role. Give the person the username and password.
* **Reset a password (Owner):** choose the user and set a new password. This renews the file key, so the old password cannot open the new file (section 9).
* **Change a role:** use the dropdown next to a user. Rules are in section 2.
* **Remove a login (Owner):** the **Remove** button. The file key is renewed, so the removed person cannot open the new file. See the warning in section 9 about old copies.
* **Notices:** when a Manager changes a role, the Owner sees a notice.
* **Old-format logins:** a login created before v4.4 shows "(old format)". It upgrades the first time that person logs in. Removing a login or resetting a password is blocked until every login has upgraded.

\---

## 7\. Stock and costing tab

This tab holds raw materials, finished goods, lots, costing, and expense pools. Staff can view it. Managers and Owners can post.

### Tabs

|Tab|Purpose|
|-|-|
|Stock|Stock on hand, reserved for orders, and available per item, lots in stock (first to expire first), and expiry alerts within 240 days.|
|Items|Add raw materials and finished goods. Set shelf life (finished goods, default 32 months), reorder level, and hold.|
|Receive raw|Record raw material bought, with supplier, cost, and payment.|
|Prepare|Turn raw material into finished goods. Choose whether the batch is made for a noted order or to stock. Each finished lot gets a cost, a preparation date, and an expiry date.|
|Orders|Note a customer order (reserves stock), mark it prepared, dispatch it (stock leaves and COGS is posted), then mark it sold (the sale is posted to the ledger). Cancel is possible until dispatch.|
|Quick sale|Sell finished goods in one step without an order. Stock is taken first to expire first. The sale is posted and COGS is worked out per sale.|
|Return|Return goods from a dispatch. Good goods go back into stock at their original cost. Damaged goods are written off.|
|Count|Enter the counted quantity. A shortage is written off to losses. A surplus needs a unit cost.|
|Write off|Write off expired, spoiled, or damaged stock with a reason.|
|Pools|Create expense pools (for example, Packaging or Freight) and see their unallocated balance.|
|Pool release|Move a pool's money into COGS for a period, at a rate per unit (or per cost basis) that the Owner or Manager sets.|
|COGS report|For the chosen period: each sale with its COGS amount and percentage, the margin, and pool balances.|
|Documents|Every stock action (receive, prepare, dispatch, return, count, write-off, release). Reverse one with a reason.|

### Rules to know

* **Receive:** the unit cost is typed by the manager. If it differs from the last purchase by more than 10%, a reason is required.
* **Pool money** entered at receiving either stays in the pool (default) or is added to the lot's cost now (tick "Infuse").
* **Expiry:** a finished lot expires after the item's shelf life from its preparation date. Stock past expiry is not sold; write it off.
* **Alerts:** lots expiring within 240 days appear in Stock. Expired lots are marked EXPIRED.
* **Pool release** uses the rate you enter. The "suggested rate" is the pool balance divided by the basis for the period. Anything not released stays in the pool as unallocated.
* **COGS** in the Summary = cost of goods dispatched (net of returns) + pool money released + losses (counts and write-offs).
* **Orders** reserve stock when noted. Dispatch takes the stock out and posts COGS. The sale enters the ledger when the order is marked sold.
* **Noting an order** is allowed even when stock is short. The message shows how many are short. Make the shortfall on the Prepare tab for that order.
* **Marking an order prepared** needs enough stock on hand for the whole order. Otherwise it is refused.
* **Make for order** links a batch to one noted order of the same item. A batch cannot be linked to a different item's order.
* **Quick sale** uses only stock that is not reserved for orders.
* **Reversing a document** undoes its stock movements and voids its ledger entries. It is blocked if the stock was already used later (reverse the later documents first) or if a return still points to a dispatch.
* Reversing a shortage count restores the stock and removes its loss.

### Orders and production: worked examples

The business works in two ways. You can make goods for a particular customer, or make goods to stock and sell them later. The figures below are examples only. Your own items, prices, and costs will differ.

**Example 1: Make for an order (made to order)**

Setup: Flour (raw) is in stock: 100 kg at 10 each. Cake (finished) has a shelf life of 32 months. No Cake is in stock.

1. **Orders tab → Note order.** Client X orders 5 Cake at 200 each, paid 0, cash account. The order is saved as ORD-0001 with status *Noted*. There is no Cake in stock, so the message says "5 short. Make it on the Prepare tab for this order."
2. **Prepare tab.** Choose Cake as the finished item, enter 5 as the quantity made, choose ORD-0001 in the "Make for order, or to stock" box, and use 10 kg of Flour.

   * The message reads: "INV-0002 posted: 5 Cake for ORD-0001, cost 20 each, expires 2029-08-28."
   * Cost per Cake is 10 kg × 10 = 100, divided by 5 = 20 each.
   * Expiry is 32 months after the preparation date (28 December 2026).
3. **Orders tab, ORD-0001.** Mark *Prepared*, then *Dispatch* when the goods leave, then *Sold* when the sale is settled.

   * Dispatch takes the 5 Cake out of stock and posts COGS (5 × 20 = 100).
   * Sold posts the 1,000 sale to the ledger.

**Example 2: Make to stock, then Quick sale**

Setup: the same Flour and Cake items as Example 1.

1. **Prepare tab.** Leave the box on "to stock". Enter 10 Cake made and 20 kg of Flour used.

   * The message reads "posted: 10 Cake to stock, cost 20 each."
   * The Stock tab now shows 10 Cake on hand, none reserved, 10 available.
2. **Quick sale tab.** A walk-in customer buys 4 Cake at 200 each, paid 800, cash account.

   * The sale is posted at once, and COGS is worked out for those 4 (4 × 20 = 80).
   * The Stock tab shows 6 Cake left.

**Example 3: An order filled from stock already prepared**

Setup: 10 Cake are already in stock from Example 2 (6 left after the quick sale).

1. **Orders tab → Note order.** Client Y orders 3 Cake at 200 each. The order is saved as ORD-0002 and reserves 3 Cake. The Stock tab shows 6 on hand, 3 reserved, 3 available.
2. **Orders tab, ORD-0002 → Prepared.** This works because enough Cake is on hand. No new production is needed.
3. Dispatch, then Sold, as in Example 1.

A Quick sale now can only use the 3 Cake that are still available, not the 3 reserved for Client Y.

**Example 4: Cancelling an order**

Client Y changes their mind before dispatch. Use *Cancel* on ORD-0002. The 3 reserved Cake become available again. Once an order is dispatched it cannot be cancelled. Use a return instead.

### Not yet in this version

* Dead stock aging review and net realizable value write-downs (planned).
* Owner withdrawal of goods through the Stock tab (use a count or write-off for now).
* Customisable dashboard (planned).

\---

## 8\. Settings

* **App version:** shows the version you are running. **Check for updates** looks for a newer version. Your data is kept when you reload.
* **Data file:** shows the linked file name, whether it is encrypted, and the last update time.
* **Recovery key:** shows whether one is set. Owners can **create a new recovery key**. The old one stops working.
* **Period lock (Owner and Manager):** entries dated on or before the lock date cannot be added, edited, or voided.
* **Overdraft limits (Owner and Manager):** how far each account (Cash, Bank, Wallet) can go below zero. Default is zero.
* **Change my password:** available to everyone. Changing it renews the file key; other users keep their own passwords.

\---

## 9\. Security: how the file is protected

**What the file holds:**

* One random **file key** encrypts all business data.
* Each login has its own **key pair**. Its private key is locked with a key made from that login's password (PBKDF2 with 310,000 rounds, plus a random salt).
* The file key is stored **wrapped** (encrypted) for each login's public key. Without a correct password, nothing can be unwrapped.
* A **recovery key pair** works the same way. Its private key is locked with the recovery key, which is shown once and never stored in the file.
* Passwords and the recovery key are never stored in readable form.

**What happens when:**

* **A login is added:** a new key pair is created for that login. The data is not re-encrypted.
* **A password changes:** that login gets a new key pair, and the file key is renewed (data re-encrypted). Other logins are re-wrapped without needing their passwords.
* **A login is removed:** the file key is renewed. The removed login's wrapped copy is dropped, so the new file cannot be opened with their password.
* **The owner uses the recovery key:** the owner is logged in and must set a new password straight away.

**Warning about old copies:** a removed person who saved a copy of the file earlier, and still knows their password, can open that old copy. Removing Drive sharing does not undo copies already downloaded. Treat anything sensitive that person could see as exposed, and change it.

**Important limits:**

* **Google Drive access is the first gate.** Anyone who can download the file can try passwords on their own computer. Strong passwords are essential.
* Use passwords of at least 12 characters. A long random phrase of four or five unrelated words works well. Do not reuse a password from another service.
* A wrong password fails cleanly. Guessing does not damage the file.
* The header of the file shows login names, roles, and save times in plain text. The business data is encrypted.
* Encryption cannot protect data on a device that is infected or unlocked by someone else.
* Losing both the password and the recovery key means losing the data permanently.

\---

## 10\. Updates

* The app checks for a newer version on its own. When one is available, a badge appears at the top.
* Choose **Reload to update**. Your data is kept, because it lives in the file, not in the app code.
* If the update badge does not appear, use **Check for updates** in Settings.

\---

## 11\. Troubleshooting

|Problem|What to do|
|-|-|
|"Wrong username or password for this file"|Check caps lock and spelling. If the Owner forgot the password, use **Forgot password? Use recovery key** on the login screen.|
|"That recovery key does not match this file"|Check each character. Letters and digits are case-free; dashes do not matter.|
|"Some users still use the old login format"|Ask each listed person to log in once. Then retry the change.|
|"The file was changed on another device"|Log out, log in again, and reload the file. Do not save over newer data.|
|"Auto-save is paused"|Press Reconnect file and allow access.|
|"That file is empty" or "damaged"|Choose the saved business\_book.json. If the file really is empty, use Start a new book, or press Sync now on the device that holds the data.|
|"Could not link the file"|Check the file is still in the shared Drive folder and that you have access.|
|"This period is locked"|An Owner or Manager must move the lock date in Settings.|
|"Stock from this document has already been used"|Reverse the later documents first, then this one.|
|"This entry came from the Stock tab"|Reverse it in the Stock \& costing tab > Documents.|
|Entry shows a red error|The entry would break a later entry. Read the message and correct the entry.|
|Phone does not link directly|Use Download file, then replace the file in Drive.|

\---

## 12\. Glossary

* **Ledger:** the list of all entries.
* **Posted:** an approved entry that affects totals.
* **Pending:** waiting for approval.
* **Void:** cancelled, with a reason. Kept in history.
* **Lot:** one batch of raw material received or finished goods prepared, with its quantity, cost, and expiry.
* **FEFO:** first expiry, first out. Stock with the earliest expiry is used first.
* **Pool:** a group of expenses (such as packaging) moved into COGS over time at a set rate.
* **Unallocated:** pool money not yet moved into COGS.
* **COGS:** cost of goods sold.
* **Encrypted file:** the single data file, unreadable without a password or recovery key.
* **Recovery key:** a backup key, shown once, that lets the Owner open the file.

\---

## 13\. Planned (not yet built)

1. **Dead stock:** aging review after a set number of days without movement, and write-down to net realizable value.
2. **Customizable dashboard** in Settings.
3. **Owner withdrawal of goods** through the Stock tab.
4. **Pool allocation by weight** (quantity and cost are available now).

\---

## 14\. Quick checklist for the Owner

* \[ ] Password is at least 12 characters and stored safely.
* \[ ] Recovery key written down and kept offline, not in the Drive folder.
* \[ ] Drive folder shared only with trusted people.
* \[ ] Weekly offline backup copy.
* \[ ] Pool rates set and released each period (Stock \& costing > Pool release).
* \[ ] Expiry alerts checked weekly; expired stock written off.
* \[ ] Period locked after each month is closed.
* \[ ] Logins reviewed monthly; unused logins removed.
* \[ ] Managers and Staff reminded not to share passwords.

\---

*This manual describes version 4.4. Update it whenever a feature is built or changed.*

