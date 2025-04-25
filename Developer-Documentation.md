Developer Documentation is about how to replicate the development environment for this project. This application is using Spectre Console based terminal for keeping track of personal purchase items allowing users to avoid purchase duplicated, and retain important documents. This application is using .NET8 SDK, xUnit for testing, and GitHub Actions for managing DevOps.

### SDK & TOOLS
* Install .NET SDK Version 8 from the official page [.NET SDK](https://dotnet.microsoft.com/en-us/download/visual-studio-sdks) or through your packages in your O.S. (ie. Linux Distro)
* Install Git from the official page [GIT](https://git-scm.com/) or through your packages in your O.S. (ie. Linux Distro)

### Clone the repository from you local
* Run the following command to clone
* `git clone https://github.com/kevinbsu/CS690-FinalProject.git`

### Testing
* CD into solution folder
  + `cd Project`
* Run the test command
  + `dotnet test`

### Running
* CD inside the project directory
  + `cd CS690-FinalProject` CD into soln
  + `cd Project` CD into project
  + `dotnet run`

### Development
* The repo is protected and cannot be directly committed to "main" branch. Please follow steps below for instructions:
1. Create new branch
2. Add your changes
3. Test locally and make sure they "pass"
4. Create your pull request

### Making a Releases (self-contained executable)
1. CD into solution directory
2. `dotnet publish`
3. `zip r CS690-FinalProject.zip *` to create zip of the executables
4. Create your version of release on Github `Release`

### To Add New Feature
* Git Clone `git clone https://github.com/kevinbsu/CS690-FinalProject.git`
* Since main is protected, create new branch and create merge request
* The merge will check for all required rulesets and pass all checks
* Use the latest release for most recent update for source code [Latest release](https://github.com/kevinbsu/CS690-FinalProject/releases)

### DevOps
* Main branch is protected and merging requires requests and pass all checks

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

### Project Modules Breakdown:
1. Frontend displays prompt and print out header, message, and table for the user interactions.
2. Backend uses create, remove, display, attach methods to get user inputs and save it to the files.
3. Data acts a persistence layer to collect and store as application memory in the logic that connect with backend.
4. Debugging logs all the messages and timestamp for developer to investigate any backend or operations error.
5. Program loads and show menu to the users and also have some operation methods.

### Data Format
tracker_items.txt
  + Apple | AppleStore | Electronic | 399.99 | 12-12-2024 

tracker_documents.txt
  + Apple | Policy | 90 days returnable | 03/12/2025 

tracker_log.txt:
  + 04/24/2025 16:49:27: Item Removed: Apple | AppleStore | Electronic | 399.99 | 12-12-2024 

### Testing
This application includes Project.Tests that uses `dotnet test` to validate Frontend, Backend, Data, Logs, and Program edge cases.

### For Deployment documentation
Check out this page: [Development Documentation](https://github.com/kevinbsu/CS690-FinalProject/wiki/Deployment--Documentation)
