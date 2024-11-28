The examples on this page are for a Linux-based machine and assume TARGET is the path to the folder that the application has been published to.

## Setting The Daily Dose

This is only required when a medication is first added or if the number of tablets in the daily dose is subsequently changed.

First, run the following command to list the current dose and show the index number for each medication:

```bash
TARGET/MedicineTracker
```

The output should look similar to the following:

![Review Stock Levels](https://github.com/davewalker5/MedicineTracker/blob/main/diagrams/Review-Stock-Levels.png)

Suppose the requirement was to change the dose of "Medication Three" from 1 tablet per day to 2. The following command would do this:

```bash
TARGET/MedicineTracker --dose 3 2
```

Where 3 is the index number (#) for the medication and "2" is the new number of tablets in the daily dose. The output would look similar to the following:

![Set Dose](https://github.com/davewalker5/MedicineTracker/blob/main/diagrams/Set-Dose.png)

The daily dose has been changed as requested and the number of days left and "last day" have been recalculated. As these now lie within the low stock warning threshold, the medication is now highlighted in yellow in the output.

## Taking Doses

### Taking A Dose Of A Single Medication

First, run the following command to list the current medication levels and show the index number for each medication:

```bash
TARGET/MedicineTracker
```

The output should look similar to the following:

![Review Stock Levels](https://github.com/davewalker5/MedicineTracker/blob/main/diagrams/Review-Stock-Levels.png)

Suppose the requirement was to record taking a dose of "Medication Three". The following command would do this:

```bash
TARGET/MedicineTracker --take 3
```

Where 3 is the index number (#) for the medication. The output would look similar to the following:

![Take Single Medication Dose](https://github.com/davewalker5/MedicineTracker/blob/main/diagrams/Take-Single-Medication-Dose.png)

The stock level for the medication has been reduced by the number of tablets in the daily dose, the last taken date has been advanced by one day and the remaining days has been updated accordingly.

### Taking A Dose Of All Medications

Suppose, instead, the requirement was to record taking a dose of all medications. The following command would do this:

```bash
TARGET/MedicineTracker --take '*'
```

Where '\*' is a wildcard maining "all medications". The output would look similar to the following:

![Take Dose For All Medications](https://github.com/davewalker5/MedicineTracker/blob/main/diagrams/Take-Dose-For-All-Medications.png)

The stock level for each medication has been reduced by the number of tablets in their daily dose, the last taken dates have been advanced by one day and the remaining days have been updated accordingly.

## Fast-Forwarding Doses

If doses haven't been recorded for a number of days, the current stock levels can be rolled forward to the current date in one command.

Fast-forwarding identifies all medications for which the dose recording is out of date and does the following for each of them:

- Decreases stock levels of a medication by the number of tablets in the daily dose multiplied by the number of days that have been skipped, down to a minimum of 0
- Adds the number of days that have been skipped to the "Last Taken" date, making it the current date

This also updates the remaining days, that are calculated on-the-fly. Note that medications where dose recording is up-to-date are not affected by fast-forwarding.

To fast-forward a single medication, in this example the one with an index number of 3, use the following command:

```bash
TARGET/MedicineTracker --fast-forward 3
```

To fast-forward all medications, use the following command:

```bash
TARGET/MedicineTracker --fast-forward '*'
```

## Un-Taking Doses

Just as Doses can be recorded as taken for one or all medications, they can also be recorded as "un-taken" in the event that a mistake's been made.

Un-taking a dose does the following:

- Adds the number of tablets in the daily dose back onto the stock level for a medication
- Rolls-back the "last taken" date to one day before its current value

This also updates the remaining days, that are calculated on-the-fly.

To un-take a single dose for a single medication, in this example the one with an index number of 3, use the following command:

```bash
TARGET/MedicineTracker --untake 3
```

To un-take a single dose for all medications, use the following command:

```bash
TARGET/MedicineTracker --untake '*'
```

## Skipping Doses

Skipping a dose rolls the "Last Taken" date for a medication forward by one day without changing the stock level.

The "remaining days" value is unaffected as the stock level hasn't changed but the "Last Day" shown in the output from the application will move forward by one day, to accommodate the fact that a dose hasn't been taken and there is now one additional dose in stock than expected had all doses been taken.

To skip a dose of a single medication, in this example the one with an index number of 3, use the following command:

```bash
TARGET/MedicineTracker --skip 3
```

To skip a dose for all medications, use the following command:

```bash
TARGET/MedicineTracker --skip '*'
```
