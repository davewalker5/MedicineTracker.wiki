The following table summarises the command line options supported by the application:

| Option         | Short Form | Arguments     | Description                                           |
| -------------- | ---------- | ------------- | ----------------------------------------------------- |
| --help         | -h         |               | Display command line option help                      |
| --add          | -a         | index tablets | Add tablets to the stock level for a given medication |
| --set          | -s         | index tablets | Set the stock level for a given medication            |
| --take         | -t         | index or '\*' | Take a dose of a medication                           |
| --untake       | -u         | index or '\*' | Un-take a dose of a medication                        |
| --fast-forward | -ff        | index or '\*' | Fast forward stock levels to the current date         |
| --skip         | -sk        | index or '\*' | Skip a dose of a medication                           |
| --dose         | -d         | index tablets | Set the daily dose for a given medication             |
| --new          | -n         | name          | Add a new, named medication                           |
| --delete       | -de        | index         | Delete a medication                                   |

Notes:

- _index_ is the alphabetical index number for a medication (see the section on Reviewing Stock Levels)
- _tablets_ indicates a number of tablets
- _name_ is a medication name, enclosed in double-quotes, and may contain spaces
