The examples on this page are for a Linux-based machine and assumes TARGET is the path to the folder that the application has been published to.

## Adding A Medication

Run the following command, replacing "My Medication" with the name of the medication:

```bash
TARGET/MedicineTracker --new "My Medication"
```

The output should look similar to the following:

![New Medication](https://github.com/davewalker5/MedicineTracker/blob/main/diagrams/New-Medication.png)

The medication has been added with a last taken date of today and no current stock. It is also shown with an alphabetical index number (#) that is used to access it via the application.

## New Medication "Last Taken" Date

The medication is added with a "last taken" date of the current date.

This means that it is not possible to use the application to record a dose taken on the day a new medication is added. This would attempt to move the "last taken" date on by one day, into the future, and the application protects against this.

To work around this, do one of the following:

- For new medications, set the stock level to that _after_ a dose the daily does has already been taken
- After setting the stock level, edit the medications data file manually, amend the "last taken" date and record doses as normal for the current day

## Deleting a Medication

First, run the following command to show the index number for each medication:

```bash
TARGET/MedicineTracker
```

The output should look similar to the following:

![Review Stock Levels](https://github.com/davewalker5/MedicineTracker/blob/main/diagrams/Review-Stock-Levels.png)

Suppose the requirement were to remove "Medication Three". The following command will do this:

```bash
TARGET/MedicineTracker --delete 3
```

Where "3" is the index number (#) for the medication to remove. The output should look similar to the following:

![Delete Medication](https://github.com/davewalker5/MedicineTracker/blob/main/diagrams/Delete-Medication.png)

Note that the index number for "Medication Four" has now changed, as it is now at position 3 in the alphabetical list.
