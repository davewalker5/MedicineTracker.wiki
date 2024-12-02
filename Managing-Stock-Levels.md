The examples on this page are for a Linux-based machine and assume TARGET is the path to the folder that the application has been published to.

## Reviewing Stock Levels

To see the current medication levels, run the following command:

```bash
TARGET/MedicineTracker
```

The output should look similar to the following:

![Review Stock Levels](https://github.com/davewalker5/MedicineTracker/blob/main/diagrams/Review-Stock-Levels.png)

Medications are listed alphabetically and each is given an alphabetical index number (#) that can be used to reference it to update stock, take doses etc.

Note that as this is an _alphabetical_ index number it may change between runs of the application if medications are added or deleted.

The application settings file (appsettings.json in the TARGET folder) contains three properties that are used to apply colour to each medication based on current stock level, as a reminder to obtain more as stock levels get low, and to calculate the "order more" date:

| Property     | Type    | Usage                                                                                              |
| ------------ | ------- | -------------------------------------------------------------------------------------------------- |
| LeadTimeDays | integer | Number of days required to obtain more medication once an order has been placed                    |
| WarningDays  | integer | When the number of daily doses drops to this level or below, medications are highlighted in yellow |
| CriticalDays | integer | When the number of daily doses drops to this level or below, medications are highlighted in red    |

Note that the number of tablets in the daily dose are accounted for so, for example, a medication that has a daily dose of two tablets will hit the "WarningDays" threshold when there are 28 tablets remaining.

## Setting Stock Levels

To set the stock level for a given medication, use the following command:

```bash
TARGET/MedicineTracker --set 3 56
```

Replace "3" with the index number for the medication to update and "56" with the number of _tablets_, not _doses_, that are in stock. The output will look similar to the following:

![Set Stock Level](https://github.com/davewalker5/MedicineTracker/blob/main/diagrams/Set-Stock-Level.png)

## Adding To Existing Stock Levels

To add a number of _tablets_ to the stock for a given medication, use the following command:

```bash
TARGET/MedicineTracker --add 3 34
```

Replace "3" with the index number for the medication to update and "34" with the number of _tablets_, not _doses_, to add. In this example, the stock level shown in the initial review (above) was 22 and this command has added 34 tablets, making a total of 56:

![Set Stock Level](https://github.com/davewalker5/MedicineTracker/blob/main/diagrams/Add-Stock.png)
