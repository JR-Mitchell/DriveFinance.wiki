## Payments

### What is a payment?

Whenever you spend or transfer money and want to keep track of it using DriveFinance, this is done by adding a payment.

### Ok, so how do I add a payment?

Once DriveFinance is [set up](https://github.com/OneSlightWeirdo/DriveFinance/wiki/Command-line-arguments#setup), payments can be added using Google Docs and/or Google Drive.
If you want to add a one-off payment, use the drive file "[Payments](https://github.com/OneSlightWeirdo/DriveFinance/wiki/Input-Drive-files#Payments)".
If you want to set up a regular payment, use the drive file "[Scheduled](https://github.com/OneSlightWeirdo/DriveFinance/wiki/Input-Drive-files#Scheduled)".

### My Payment file is getting a bit long / is set up for a previous date!

Familiarise yourself with the section on [Payment control tags](https://github.com/OneSlightWeirdo/DriveFinance/wiki/Input-Drive-files#Control-tags).
In particular, look at the `[send]` tag if you have too many payments in your Payment file;
and look at the `[datenow]` tag to ensure payments are recorded on the correct date.

### I buy coffee nearly every day from the same place. Do I really have to type in the same cost every day?

Luckily for you, I also bought coffee nearly every day from the same place whilst developing this.
You can set up a payment shortcut using the drive file "[Shortcuts](https://github.com/OneSlightWeirdo/DriveFinance/wiki/Input-Drive-files#Shortcuts)".
Once this is done, this shortcut (including the leading "*") can be used in the Payments and Scheduled files instead of writing out the full payment.

### I accidentally put a payment in wrong! What can I do?

Using the --tinker command line option, you can add, modify or delete payments directly on the active database.
For more information, see [the wiki page on command line arguments](https://github.com/OneSlightWeirdo/DriveFinance/wiki/Command-line-arguments#tinker).

## Accounts

### What is an account?

If you store money in a bank, you might have one or multiple bank accounts.
You may also keep a certain amount of money in cash, or have given a loan to a friend which they now owe you for.
In the eyes of DriveFinance, these things are all the same - just a container that can have a certain amount of money (or debt] in it, and that transfers and payments can be made from.

### How can I set up an account?

If it doesn't already exist, an account will be automatically created with an initial balance of £0 when it is used as the paying account for a purchase, or either the sender or receiver in a transfer.
You can also manually set up an account (or change the initial balance for an account) in multiple ways:

* Using the drive file "[Balances](https://github.com/OneSlightWeirdo/DriveFinance/wiki/Input-Drive-files#Balances)"
* Using the [--setup command line option](https://github.com/OneSlightWeirdo/DriveFinance/wiki/Command-line-arguments#tinker)
* Using the [--tinker command line option](https://github.com/OneSlightWeirdo/DriveFinance/wiki/Command-line-arguments#tinker)

### My balance for an account is different to what DriveFinance says it is!

This is a troublesome situation.
First, check that you set up the initial balance correctly for this account.
If you have, the only alternative explanation is that there have been some payments or transfers to/from this account that you haven't tracked using DriveFinance.

You can view payments either:
using the [--tinker command line option](https://github.com/OneSlightWeirdo/DriveFinance/wiki/Command-line-arguments#tinker)
or
by generating a "[Report](https://github.com/OneSlightWeirdo/DriveFinance/wiki/General-concepts#Report)" of the relevant period
and then compare them to bank statements / your own memory to figure out what is missing.

If you've explored all avenues, can't work out what is missing and just want to give up, you can create a 'discrepancy' payment, which represents a payment to or from the account that has gone gosh-knows-where.
A discrepancy can be generated in multiple ways:

* Using the drive file "[Balances](https://github.com/OneSlightWeirdo/DriveFinance/wiki/Input-Drive-files#Balances)"
* Using the [--tinker command line option](https://github.com/OneSlightWeirdo/DriveFinance/wiki/Command-line-arguments#tinker)

Whichever method you use, you should provide DriveFinance with the actual balance the account should have, and it will calculate how much the discrepancy payment should be.
If, after making a discrepancy check, you later realise why the discrepancy existed, you should input it normally and then do another discrepancy check.

## Reports

### What is a report?

A report is a .pdf document, saved to your Google Drive, on which you can view a particular subset of the information stored on DriveFinance in aesthetically pleasing form.

### How do I set a report up?

Both the [--setup](https://github.com/OneSlightWeirdo/DriveFinance/wiki/Command-line-arguments#setup) and [--tinker](https://github.com/OneSlightWeirdo/DriveFinance/wiki/Command-line-arguments#tinker) command line options provide access to report creation tools.
For more information, view the [dedicated page on report configuration](https://github.com/OneSlightWeirdo/DriveFinance/wiki/Configuring-reports)

### How do I generate a report?

Reports with the `autodo` tag set to `1` will automatically be generated and uploaded to the drive, unless the command line argument `-nr / --noreport` is used.
Reports may also be manually generated and uploaded to the drive using the [--report command line option](https://github.com/OneSlightWeirdo/DriveFinance/wiki/Command-line-arguments#report).

### Boy, this report stuff sure is confusing. LaTeX? json files? function calls?

Yes, unfortunately that's the way it is.
I made this program for my own personal use, and only made it public when a close friend recommended it.
I hope to make this all easier to do in the future - in the meantime, I have provided an example report, "[Weekly Report](https://github.com/OneSlightWeirdo/DriveFinance/blob/master/report_json/Weekly%20Report.json)".
Hopefully you can achieve what you want by modifying and/or cloning this.
If not, I apologise.


