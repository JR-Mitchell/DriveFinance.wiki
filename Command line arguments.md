The basic DriveFinance functionality is achieved by calling

```sh
$ python run.py
```

The following command line arguments are available:

### -h, --help

Brings up a help message with details on all command line arguments, and then exits.

### -t, --tinker

Opens an interface for calling commands, including commands for the modification of stored financial data.

Documentation of all callable commands can be found at the [dedicated page for tinker tools](https://github.com/OneSlightWeirdo/DriveFinance/wiki/Tinker-tools).

### -s, --setup

Runs the setup flow, performing all necessary initial setup if not already done, and allowing easy access to other setup tools.

In order, this command does the following:

1. If no `config.ini` file exists, creates one, displaying an interface to fill it in

    This includes setting up the __default drive folder name__ (mandatory), as well as default payment and transfer accounts (optional).

2. If no auth token for Google Drive exists, runs the flow to generate it.

    Note that this step requires interaction with a pop-up browser window, and therefore cannot be performed remotely via ssh.

3. If any of the four Drive files 'Payments', 'Scheduled', 'Shortcuts' or 'Balances' are absent from the Drive folder, generates these.
4. If any of the directories `databases`, `templates` or `report_config` do not exist, creates them.
5. (Only if a `config.ini` file was not created in stage 1) allows the user, if they wish, to modify values in `config.ini`.
6. Allows the user, if they wish, to initialise an [account](https://github.com/OneSlightWeirdo/DriveFinance/wiki/General-concepts#Accounts).
7. Allows the user, if they wish, to set up [shortcuts](https://github.com/OneSlightWeirdo/DriveFinance/wiki/Input-Drive-files#Shortcuts).
8. Allows the user, if they wish, to create, modify or clone [reports](https://github.com/OneSlightWeirdo/DriveFinance/wiki/General-concepts#Reports).

    More information about report creation / modification can be found at [this dedicated page](https://github.com/OneSlightWeirdo/DriveFinance/wiki/Configuring-reports)

### -r REPORT, --report REPORT

Generates and uploads financial report with name REPORT.
This suppresses the generation of reports marked with 'default'.
This argument and the --noreport argument cannot be used simultaneously.

### -nr, --noreport

Suppresses the generation of reports.
This argument and the --report argument cannot be used simultaneously.

### -ni, --noinput

Suppresses the reading in of all files from the Google Drive.

### -f FOLDERNAME, --foldername FOLDERNAME

Runs all commands on the drive folder specified by FOLDERNAME rather than the default folder.
