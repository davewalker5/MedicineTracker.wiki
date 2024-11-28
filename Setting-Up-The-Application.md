## Compiling the Application

> [!CAUTION]
> **If you have already set up the application, are installing a new version and have the medications data file stored in the TARGET folder that the publish command, below, publishes to, you MUST take a backup of the medications data file BEFORE publishing the new version to the folder, as the publication process will overwrite any pre-existing medications file in that folder. The backup can be copied back post-publication**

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

Change the value of the "DataFile" key to be the absolute path to the location on the local machine where the medications data file is to be stored. At that location, create a JSON format file with the following content:

```json
[]
```

## Testing the Application

The publish command creates an executable in the TARGET folder named as follows:

| OS      | Executable Name     |
| ------- | ------------------- |
| Windows | MedicineTracker.exe |
| MacOS   | MedicineTracker     |
| Linux   | MedicineTracker     |

To test the application, run the executable with no parameters. The output should look as follows, as the medications file is currently empty:

![Empty Medications File](https://github.com/davewalker5/MedicineTracker/blob/main/diagrams/Empty-Medications-File.png)


## Installing a New Version

To be completed
