## About the Medicine Tracker

The Medicine Tracker is a simple command-line application for tracking the usage and current stock of medications for an individual.

Each medication has a name, a daily dosage, a stock level and a record of the date that medication was last taken.

As the structure is extremely simple and the number of medications for an individual are likely to be relatively small, the application uses a single JSON format file to store the medication data rather than a database.

Features include:

- Addition and removal of medications
- Maintenance of the daily dosage for each medication
- Maintenance of stock levels by:
  - Specifically setting the stock level
  - Adding tablets to the existing stock level
  - Visual indication of low stock levels
- Doses may be accounted for by:
  - "Taking" the daily dosage for one or all medications
  - "Un-taking" the daily dosage for one or all medications, in case of error
  - "Fast-forwarding" the current stock levels from the stock date to today, assuming all intervening doses have been taken
  - Skipping the daily dosage for one or all medications

Not included in the current version are:

- Support for multiple doses per day
- Dose history
- Timing of doses and alerting when a dose is due

The project includes the following components:

| Component    | Language | Purpose                                                               |
| ------------ | -------- | --------------------------------------------------------------------- |
| Entities     | C#       | Tracker entities (medications, exceptions, etc.)                      |
| Logic        | C#       | Business logic for maintenance of medications, doses and stock levels |
| Console Tool | C#       | Command-line application front-ending the business logic              |

- NuGet packages are available for the entities and logic
