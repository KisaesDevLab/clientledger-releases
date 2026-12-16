# Changelog

What changed in each ClientLedger version, newest first.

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
