# Changelog

What changed in each ClientLedger version, newest first.

## 0.1.0-beta.6

Known problems in this beta are listed in [KNOWN-ISSUES.md](KNOWN-ISSUES.md).

- **Pay Bills asks first.** Choosing Pay (or Save & Close) now shows how many bills, the total, the account and the date, and pays only when you choose **Pay**. **Go back** pays nothing. If anything changes before you confirm, it asks again with the new figures.
- **Ctrl+D has one meaning.** Ctrl+D deletes the transaction in a form and copies down in a list. Make Deposit no longer has a shortcut; open it from the Banking menu or the Home page.
- **Help menu links.** **Help > GitHub Issues** shows the problems already reported, and **Help > GitHub Discussions** is the place for questions and ideas. Both open in your web browser only when you choose them.
- **Clearer wording.** The recovery key screen says the key can't be shown again and how an Admin makes a new one, Preferences points to the backup schedule under the File menu, and the status bar says "View-only" for read-only users. Users and Permissions lists what the Transactions permission covers.
- **Bookkeeping engine update.** Tighter permission checks, and fixes to banking, bills, checks and sales found while writing the staff training manual.

## 0.1.0-beta.5

Known problems in this beta are listed in [KNOWN-ISSUES.md](KNOWN-ISSUES.md).

- **Switching from QuickBooks Desktop.** On the Open Company screen, "Switch from QuickBooks Desktop" opened the bank file import by mistake. It now starts a new company and, once the company is made, opens the QuickBooks Desktop import in it. The last New Company page says the import is open and leaves out opening balances, which the import brings in.

## 0.1.0-beta.4

Known problems in this beta are listed in [KNOWN-ISSUES.md](KNOWN-ISSUES.md).

- **Install for all users.** Setup now asks whether to install just for you (the default, no administrator needed) or for everyone on this computer. An all-users install goes into Program Files, puts shortcuts on every account, and each Windows user still keeps their own companies. Updates keep the choice you made the first time.
- **Industry charts after a slow start.** New Company could say this version "can't offer industry charts" when ClientLedger was slow to start. It now checks again, shows "Checking…" and offers Try again instead.
- **Receive Payment totals.** The totals no longer stay on "Updating…" before you choose a customer. They show a dash until there is something to add up, or "Can't calculate" if the figures can't be worked out.
- **Practice company.** The Project Profitability report lists each project on its own row, and the backup history no longer shows a made-up failed backup.
- **Fixes.** The two password boxes in New Company line up, and the invoice Tags column is visible on a 1280-pixel-wide screen.

## 0.1.0-beta.3

Known problems in this beta are listed in [KNOWN-ISSUES.md](KNOWN-ISSUES.md).

- **Simple Mode.** For owners who only track money in and money out. Turn it on in Company Information (or answer "money in and out only?" in New Company) and invoices, bills, journal entries and the other accrual forms are hidden from menus, keys and the Home page. Anything you already saved still opens. An administrator can show all commands for one session.
- **Industry charts of accounts.** New Company now walks you through choosing one of 32 industry charts, with a description of every account and a review step before anything is made. Farms choose crops and livestock, and livestock brings the feed accounts. The Chart of Accounts can add accounts from an industry list and can merge two accounts into one, with a backup first.
- **Bank Feed line fields.** Type a payee, memo, tag, check number and date right on each bank line. The amount always comes from the bank. Picking a payee suggests the account it used before, a new payee can be added on the spot, and payee names can be cleaned up from the bank's text. An Account column shows which bank or card account each line belongs to.
- **Spreadsheet import of checks, deposits and transfers.** Bring in checks, card charges, withdrawals, deposits and transfers from a spreadsheet. Likely duplicates and new payee names are shown before anything is saved, a negative amount turns a check into a deposit (and the other way round), and the whole import can be undone.
- **Consistent lists.** Every list, from the Chart of Accounts to the print queues, now looks and works the same: sort by any column, Ctrl+F to find, a count at the bottom, and Copy, Export to CSV or Excel, and Print. Column widths and order are remembered.
- **Easier to read.** Text, borders and disabled buttons meet accessibility contrast in light and dark themes, no text is smaller than 12 pixels, and colour is never the only way something is shown.
- **Quick Add in the Register.** Type a new payee in the register and ClientLedger offers to add it as a vendor or customer without losing the rest of the entry.
- **Account number in its own column.** Reports exported to Excel or CSV can put the account number and account name in separate columns, ready for a pivot table.
- **Tags on lines only.** Tags are now chosen on each line of a form, not once at the top, so every amount carries exactly one tag and reports by tag add up. Invoices, sales receipts and credit memos have a Tags column, and your default tag fills new lines. An older entry with a tag at the top moves it onto its lines when you open it and tells you before you save.
- **Smoother keyboard entry.** Date fields select their date when you tab into them, so typing replaces it. A held or repeated Enter no longer saves a form twice. Enter Bills keeps the dates you type, and General Ledger subtotals name their account.
- **Fixes.** An empty register now offers its entry row, the desktop shortcut has the ClientLedger icon, standard reports can't be renamed by mistake, and many smaller fixes to the Bank Feed, lists, pickers and reports.

## 0.1.0-beta.2

Known problems in this beta are listed in [KNOWN-ISSUES.md](KNOWN-ISSUES.md).

- **Bring in a QuickBooks Desktop company.** A step-by-step import reads your company straight from QuickBooks Desktop or from a backup file. It brings in your lists, your transactions, opening balances and inventory history, and it checks the totals against QuickBooks before anything is kept. You can choose a start date and carry earlier years in as opening balances. Every import takes a backup first and can be discarded.
- **Report packs.** Put several reports into one document with a cover page and contents, set the dates once, and print or save it as a PDF.
- **Custom fields.** Add your own fields to customers, vendors, items and sales forms, and use them on forms and in reports.
- **Form designer.** Design your own invoice, estimate, statement and credit memo layouts: fonts (now including a serif face), columns, logo, footer and your custom fields, with a live preview.
- **Group items.** Sell several items as one line on an invoice and print the parts or just the group.
- **Projects.** Track income and costs by project on invoices, bills, checks and other forms, with project profit reports.
- **Lighter on your computer.** ClientLedger uses less memory and processor time when idle, pauses background work while minimised and has a low-power setting.
- **Safer.** Stronger protection for the AI assistant's access, document reading runs in a restricted sandbox, and a backup that cannot be opened is refused in plain words before anything changes.
- **Save Support File.** Help › Save Support File saves a .zip with the last week of ClientLedger's logs and its version details, to attach when you report a problem. Amounts, email addresses, tax ID numbers, names it recognises, your user and computer names and network addresses are replaced first, but it can miss some, so look through it before you send it. Nothing is sent anywhere unless you attach it yourself.
- **Back Up asks where, the first time.** The first time you back up, ClientLedger asks which folder to use (a USB drive or another disk is safest) and remembers it. This includes owners coming from beta.1 whose backup folder was simply the app's own default. Until you choose one, automatic backups are still made and kept in the app's own folder, and if your chosen drive is unplugged ClientLedger tells you instead of saving somewhere else.
- **Bills with no terms.** A bill with no payment terms is now due on its bill date, so it shows as due on the Home page and in Unpaid Bills. Pay Bills also lists older bills that were saved with no due date.
- **Clearer Audit Trail.** The Audit Trail, its CSV and its PDF now describe changes in plain words: field captions instead of internal names, accounts, customers, vendors and items by name, and amounts with two decimals. It now also shows the new value of each change, not only the old one.
- **Invoices you haven't sent.** Invoice lists and reports call an invoice you haven't emailed or printed **Not sent** instead of Draft. It was always in your books.
- **A more realistic practice company.** The practice company is now built from real invoices, bills and payments, so what customers owe you and what you owe vendors add up the way your own books will.
- **Fixes.** Many smaller fixes to registers, bills, imported transactions, the help pages and printing.

## 0.1.0-beta.1

- First beta for Windows 10 and 11 (64-bit): installer and portable zip.
