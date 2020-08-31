## Payments

This is a more in-depth look at the "Payments" Google Drive file.
If you are unfamiliar with the concept of payments in DriveFinance, I would recommend first reading [this](https://github.com/OneSlightWeirdo/DriveFinance/wiki/General-concepts#Payments).

A line in the "Payments" file will be one of five things:

1. A [blank line](https://github.com/OneSlightWeirdo/DriveFinance/wiki/Input-Drive-files#Blank-lines)
2. A [payment](https://github.com/OneSlightWeirdo/DriveFinance/wiki/Input-Drive-files#Payment-lines)
3. A [comment](https://github.com/OneSlightWeirdo/DriveFinance/wiki/Input-Drive-files#Comment-lines)
4. A [shortcut](https://github.com/OneSlightWeirdo/DriveFinance/wiki/Input-Drive-files#Shortcut-lines)
5. A [control tag](https://github.com/OneSlightWeirdo/DriveFinance/wiki/Input-Drive-files#Control-tags)

### Blank lines

Blank lines do nothing, and are ignored during processing.

Example line:
```

```

### Payment lines

Payment lines are used to write about a payment (either a purchase or a transfer) that you have made

A purchase takes the form:
```
£(amount) spent on (item) paid by (account)
```

A transfer takes the form:
```
£(amount) transferred from (sender) to (recipient)
```

Example lines:
```
£3.72 spent on bus fare paid by cash
£20 transferred from card to Keith
```

#### Good practice: naming consistency

Note that it is good to be consistent with naming, as an input such as
```
£15 spent on games paid by card
£12.10 spent on video games paid by credit card
```
will lead to DriveFinance assuming "card" and "credit card" are two completely different, unrelated accounts,
and that "games" and "video games" are two unrelated categories that money can be spent on.

#### Payments with default accounts

If a default payment account was set up during setup, a line of the form:
```
£(amount) spent on (item)
```
will come out of this defaultaccount.

Similarly, if default transfer accounts are set up, the following forms are available:
```
#Transfers "amount" from "account" to default receiving account
£(amount) transferred from (account)
#Transfers "amount" from default sending account to "account"
£(amount) transferred to (account)
#Transfers "amount" from default sending account to default receiving account
£(amount) transferred
#Transfers "amount" from default sending account to default receiving account
£(amount) taken out
```

### Comment lines

Comment lines, starting with the "#" character, allow you to add text that will be ignored during processing.
Comments can also be added at the end of any other line, and all text after the "#" will be ignored during processing.

Example lines:
```
#I do nothing!
£18.20 spent on music #That CD cost an arm and a leg!
```

### Shortcut lines

If you are unfamiliar with the concept of shortcuts in DriveFinance, I would recommend first reading [this](https://github.com/OneSlightWeirdo/DriveFinance/wiki/Input-Drive-files#Shortcuts).
Once you have set up a shortcut, any line featuring exclusively that shortcut will be interpreted as the shortcut payment command.

Example lines:
```
*top up #Where *top up has been set up as a shortcut in the Shortcuts Drive file
*morning coffee #Where *morning coffee has been set up as a shortcut in the Shortcuts Drive file
```

### Control tags

Control tags are bits of text enclosed in square brackets, e.g `[command]`.
These give particular information to DriveFinance during processing.

#### The `[timestamp of last calculation]` tag

This tag is automatically generated at the very top of the document whenever DriveFinance updates it.
This tag should never be removed, nor should any text be written before it, and the user should not write this tag anywhere else in the file.

#### The `[datenow]` tag

This tag tells DriveFinance the date that payments were made on.
These tags are formatted
```
[datenow: DD/MM/YY]
```
and all payments after a `[datenow]` tag will be recorded as occuring on the date given, unless another `[datenow]` tag is given.

Example lines:

```
[datenow: 22/03/19]
£5 spent on presents paid by card #Bought this on the 22nd
£20 transferred from card to Amy #Sent Amy this money on the 22nd
[datenow: 27/05/20]
*top up #The 27th is the most recent [datenow] tag, and so DriveFinance knows I topped up on this day
```

One `[datenow]` tag is automatically generated at the very top of the document whenever DriveFinance updates it.
The user should not remove this top tag, but should feel free to add further `[datenow]` tags below it to ensure their payments are recorded for the correct date.

#### The `[send]` tag

This tag tells DriveFinance to confirm a group of payments, storing them permanently into a `.h5` database and removing them from the "Payments" file.
When the `[send]` tag is added, all payments **above** it will be removed from the file and a modified Payments file will be uploaded to the Drive, containing a fresh `[timestamp of last calculation]` tag and all the lines below the `[send]` tag.
Once a `[send]` tag has been added, no further modifications should be made to the "Payments" file, as these may be overwritten when the updated file is uploaded.

Example lines:

Before running `run.py` at 12:30

```
[timestamp of last calculation: 12:00:00]
[datenow: 22/03/19]
£5 spent on presents paid by card
[send]
£20 transferred from card to Keith
```

After running `run.py` at 12:30

```

[timestamp of last calculation: 12:30:00]
[datenow: 22/03/19]
£20 transferred from card to Keith
```

## Balances

The Balances file allows you to remotely set an initial balance for, or perform a discrepancy check for, an account.
If you are unfamiliar with these ideas, I would recommend first reading [this](https://github.com/OneSlightWeirdo/DriveFinance/wiki/General-concepts#Accounts).

A command in the Balances file consists of two parts: the __command name__ and the __command arguments__.
In the file, the command name and arguments are separated by a colon, and the arguments are each separated by a comma; i.e 
`command-name:arg1,arg2,arg3...`.
There are two commands, the [`init` command](https://github.com/OneSlightWeirdo/DriveFinance/wiki/Input-Drive-files#The-init-command) and the [`check` command](https://github.com/OneSlightWeirdo/DriveFinance/wiki/Input-Drive-files#The-init-command)

### The `init` command
The `init` command sets the initial balance for an account.
It takes two arguments:
1. The name of the account to initialise
2. The initial balance for this account

Example line:
```
init:debit card,£50
```

### The `check` command
The `check` command updates DriveFinance with the current real-world balance of an account, creating and/or deleting discrepancy payments if this balance differs from what DriveFinance has calculated the account balance to be.
It takes two arguments:
1. The name of the account to update the balance of
2. The current real-world balance of the account

Example line:
```
check:pocket change,£3.22
```

## Shortcuts

Shortcuts are a useful tool allowing you to more easily input payments that you regularly make.
A shortcut in the Drive Shortcuts file consists of 2 parts: the shortcut __name__ and the shortcut __command__.

The __name__ consists of the asterisk character (*) followed by any sequence of characters you please, except a colon (:).
For instance, if you wished to create a shortcut for the bus fare you pay nearly every day, you could name it `*bus fare`.
The __command__ is simply any payment command (see [payment lines](https://github.com/OneSlightWeirdo/DriveFinance/wiki/Input-Drive-files#Payment-lines)).
In the Shortcuts file, you may simply write the name and then the command, separated by a colon, and then wherever you would previously have written out the full command, you can instead write the shortcut name (including the asterisk)

Example lines:

```
#The below line sets up the '*top up' shortcut
*top up:£10 spent on top up
#The below line sets up the '*morning coffee' shortcut
*morning coffee:£1.90 spent on coffee
```


