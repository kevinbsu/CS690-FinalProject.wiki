This document is designed to assist semi-technical person to run and maintain the application.

### Download the executable
* Go to Latest releases
  + https://github.com/kevinbsu/CS690-FinalProject/releases/
* Download the executable `CS690-FinalProject.zip`
* Unzip to your local

### Running the application
* Install the [.NET runtime](https://dotnet.microsoft.com/en-us/download/dotnet/8.0)
* Go inside the directory where you unzipped the executable (note: you can also right click on the file and select open terminal tab) 
* Run the following command
  + `dotnet Project.dll`

### SDK & Tools
* .NET SDK 8.0 or later
* Git for source code and GitHub Actions -- DevOps to automate build and tests
* This releases tested on macOS, but can be executed on other platforms

### Test the new releases (source code)
* Download the latest version of source code (zip)
* unzip to local
* cd into Project directory
* dotnet test

### Project Structure
+ Project/Frontend/ConsoleUI.cs
+ Project/Backend/Operations.cs
+ Project/Data
  - /DataStore.cs
  - /FileStore.cs
+ Project/Debugging/Logs.cs
+ Project/Program.cs
+ 3 txt files (tracker_items, tracker_documents, tracker_log)
+ Project.Tests
  - /Backend.cs
  - /Frontend.cs
  - /Data.cs
  - /Log.cs

### For Console Interactions:
* Please check out : [User Documentation](https://github.com/kevinbsu/CS690-FinalProject/wiki/User-Documentation)
* Menu functionality includes 6 options to choose: Create Item, Remove Item, AttachDocument, Display Item Details, Display All, Exit.
* All Data are saved in tracker_items (for all item details), tracker_documents (for all document details), and tracker_log( for all user actions with timestamp)
* The application uses Console.Clear() to make the user interactions more appealing and clear out previous operations.
* All Logs in tracker_log are retained unless user manually remove it. For other txt files, user can simply remove the item or delete the files.
