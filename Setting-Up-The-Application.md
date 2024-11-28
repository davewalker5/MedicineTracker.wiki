> [!CAUTION]
> **If you have already set up the application, are installing a new version and have the medications data file stored in the TARGET folder that the publish command, below, publishes to, you MUST take a backup of the medications data file BEFORE publishing the new version to the folder, as the publication process may overwrite any pre-existing medications file in that folder. The backup can be copied back post-publication**

## Compiling the Application

To build the application, use a terminal window to change to a folder holding a working copy of the solution then run the following command:

```bash
dotnet publish MedicineTracker/MedicineTracker.csproj -c Release -r RID --self-contained -o TARGET
```

Replace "RID" with the .NET runtime identifier for the target platform and "TARGET" with the path to a folder on the local machine that the compiled application is to be accessed from.

Example RIDs are:

| RID       | OS      | CPU          |
| --------- | ------- | ------------ |
| win-x64   | Windows | 64-bit Intel |
| osx-x64   | MacOS   | 64-bit Intel |
| linux-x64 | Linux   | 64-bit Intel |

A full catalog of supported RIDs is available at the following URL:

[https://learn.microsoft.com/en-us/dotnet/core/rid-catalog](https://learn.microsoft.com/en-us/dotnet/core/rid-catalog)

The output from the publish command should look similar to the following:

```bash
Restore complete (1.6s)
  MedicineTracker.Entities succeeded (0.4s) → MedicineTracker.Entities/bin/Release/net9.0/MedicineTracker.Entities.dll
  MedicineTracker.BusinessLogic succeeded (0.2s) → MedicineTracker.BusinessLogic/bin/Release/net9.0/MedicineTracker.BusinessLogic.dll
  MedicineTracker succeeded (1.0s) → /Users/dave/MyApps/MedicineTracker/

Build succeeded in 3.9s
```

## Configuring the Application Settings

The publish command will create a file called "appsettings.json" in the TARGET folder specified in the previous section. Edit this file:

```json
{
  "ApplicationSettings": {
    "WarningDays": 14,
    "CriticalDays": 7,
    "DataFile": "medications.json"
  }
}
```

Change the value of the "DataFile" key to be the absolute path to the location on the local machine where the medications data file is to be stored.

## Creating a New Medications Data File

If this is a new installation, create a JSON format file at the path pointed to by the "DataFile" property in the application settings with the following content:

```json
[]
```

If this is an update to an existing installation and the data file is located in the TARGET folder, copy the backup taken before the update was published back into the TARGET folder.

If this is an update to an existing installation but the data file is _not_ located in the TARGET folder, no action is required.

## Testing the Application

The publish command creates an executable in the TARGET folder named as follows:

| OS      | Executable Name     |
| ------- | ------------------- |
| Windows | MedicineTracker.exe |
| MacOS   | MedicineTracker     |
| Linux   | MedicineTracker     |

To test the application, run the executable with no parameters. The output should be a table showing the currently configured medications, dose information and stock levels. If this is a new installation, and there are no medications configured, the output will consist of the title and table headers, only, with no table rows:

![Empty Medications File](https://github.com/davewalker5/MedicineTracker/blob/main/diagrams/Empty-Medications-File.png)

## Installing a New Version

To install a new version, first check out the latest version of the repository then follow the steps on compiling and configuring the application, above, noting the requirement to back-up the existing medications data file, first, if it's held in the TARGET folder.
