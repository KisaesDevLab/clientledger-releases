# Known issues in 0.1.0-beta.4

Things we know about and have not fixed yet. Tell us on the issues page if you find others.

## Installing

- An install for all users has been tested less than one just for you. If it gives you trouble, uninstall it (your companies are kept) and install just for you.
- Each Windows account can have only one copy. To switch between "just for me" and "all users", uninstall first; your companies are kept.

## Speed and resources

- ClientLedger uses about 580 MB of memory and a little more idle processor time than we aim for (about 1.6% instead of 0.5%). We will reduce both after the beta.
- Some reports, such as the cash-basis Profit and Loss, are slower than in earlier test builds. They are still quick enough to use.
- Background jobs, such as retrying a failed task, can wait up to 15 seconds and pause while the app is minimised.
- We have not tested the minimum computer, low-power mode or minimised quit on a wide range of hardware.

## QuickBooks Desktop import

- Some parts of the import have been checked against test data only, not against many real QuickBooks companies. Always compare the totals the import shows with QuickBooks before you rely on the result.
- The cash-basis Profit and Loss from an imported company is for information only until it is checked against real files.
- Importing from a computer with a very large inventory history has not been timed.

## Projects, custom fields and forms

- Opening Splits on a one-line deposit drops the line's project.
- A cost from another project shows "Can't calculate" without a reason until you save.
- Reports can group by project but not yet filter by it, and a few report headings and empty dates read awkwardly.
- A group item's total prints blank, not 0.00, when there is nothing to total.
- A form that is already open does not offer a custom field made after it was opened; close and reopen it.
- The AI Activity list shows a general reason when a project is refused.
- The AI bookkeeper has no tools for custom fields or form designs.
- MyBooks Online has no screens yet for projects, custom fields, form designs or group items. If you use them, tell your accountant, because they may not see them after importing your transfer file.

## Tags, Bank Feed and spreadsheet import

- Saving an older invoice or credit memo that had a tag at the top removes the tag from its Accounts Receivable and sales tax lines. The income lines keep theirs, so income by tag is unchanged; a balance sheet by tag can change for such an entry.
- Transaction Detail by Account does not yet split amounts by tag.
- In the practice company, checks and card charges don't keep line tags, so its tag reports leave them out. Your own company is not affected.
- A card refund in a spreadsheet (a negative card charge) can't be imported yet.
- When a Bank Feed line points at an account that was merged away, the message does not name the account it was merged into.

## Report packs

- Some keyboard shortcuts for packs are missing from the status bar and the shortcut list.
- The contents page lists a saved Profit and Loss as "Profit & Loss", and the separators between names can print as an unknown mark.
- The Memorize window in a report does not say which packs use the report.

## Backup, restore and sign-in

- After a restore, a sign-in from before the restore may keep working until it expires.
- If a Windows administrator resets your Windows password, the stored secrets may become unreadable and ClientLedger will ask you to set them up again.
- A transfer file made for your accountant cannot be imported back into ClientLedger. Use a backup to restore.

## Support files

- Help › Save Support File removes amounts, emails, addresses on your network and other private details it recognises. It can miss names written inside a message, phone or account numbers with dashes, and folder names outside your user folder. Look through the file before you send it to anyone.

## Not yet tested by hand

- Using the form designer and the invoice grid with only the keyboard, and at 200% zoom.
- Screen readers.
