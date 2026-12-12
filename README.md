# ClientLedger

ClientLedger is desktop bookkeeping for US small business owners. It runs on
your own computer, works without an internet connection, and sends nothing
anywhere. Keeping the books of a business you own, control, or work for is
free.

Website and user guide: https://www.clientledger.net

## Download

- **All versions, including betas:** https://github.com/KisaesDevLab/clientledger-releases/releases
- **Latest stable version:** https://github.com/KisaesDevLab/clientledger-releases/releases/latest
  (available once the first stable version is out; until then use the link above)

Requirements: Windows 10 (22H2) or Windows 11, 64-bit.

Each release has:

- `ClientLedger-Setup-x64.exe`: the installer. It installs for your Windows
  account only and does not need an administrator password.
- `ClientLedger-windows-x64.zip`: a portable copy. Unzip the whole folder and
  run `clientledger.exe`.
- `SHA256SUMS.txt`: checksums of the files above.

### Check your download

In PowerShell, in your download folder:

```
Get-FileHash .\ClientLedger-Setup-x64.exe -Algorithm SHA256
```

The hash must match the line for that file in `SHA256SUMS.txt`.

### Windows SmartScreen

The installer is not signed yet, so Windows may say "Windows protected your
PC". Click **More info**, then **Run anyway**.

## Your data

Your companies, backups and settings are kept in `%LOCALAPPDATA%\ClientLedger`.
Uninstalling ClientLedger removes the program only; your data stays, unless
you tick "Also delete my company data" and confirm. An uninstall run silently
(for example by winget) never deletes your data.

## Problems and questions

- Report a problem: https://github.com/KisaesDevLab/clientledger-releases/issues/new/choose
- **Never attach or paste client data, tax documents, company files, backups,
  license keys, or screenshots showing them.**
- Anything involving client data, and security reports: support@kisaes.com

## Source code

License holders can request access to the source code by email to
support@kisaes.com.

## License

ClientLedger is licensed under the VibeMyFirm Community License 1.0
(`LICENSE.md`). ClientLedger is not affiliated with Intuit or QuickBooks.
