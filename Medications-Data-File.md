## File Format

The medications data file is a JSON format file, referenced form the application settings file for the application, containing a list of JSON objects, one for each medication. Each medication has the following properties:

| Property  | Type    | Usage                                                   |
| --------- | ------- | ------------------------------------------------------- |
| Name      | string  | The name of the medication displayed by the application |
| Stock     | integer | Number of tablets remaining                             |
| LastTaken | date    | The date a dose of that tablet was last taken           |
| DailyDose | integer | Number of tables per daily dose                         |

For example, the following shows an example file defining two medications:

```json
[
  {
    "Name": "One",
    "Stock": 7,
    "LastTaken": "2024-11-27T00:00:00",
    "DailyDose": 1
  },
  {
    "Name": "Two",
    "Stock": 14,
    "LastTaken": "2024-11-27T00:00:00",
    "DailyDose": 1
  }
]
```
