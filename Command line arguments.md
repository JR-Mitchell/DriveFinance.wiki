The basic DriveFinance functionality is achieved by calling

```sh
$ python run.py
```

The following command line arguments are available:

 - -h, --help				Brings up information about usage and command line arguments 
 - --setup					Performs initial setup, and allows easy access to report creation, account initialisation etc.
 - -t, --tinker				Opens a UI for modifying stored information
 - -r, --report	reportname	Generates the report with specified name
 - -nr, --noreport			Overrides the default behaviour, preventing generation of default reports
 - -ni, --noinput			Overrides the default behaviour, preventing the reading or writing of files from/to Google Drive
