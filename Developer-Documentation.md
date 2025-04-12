Developer Documentation is about how to replicate the development environment for this project.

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

### Making a Releases
1. CD into solution directory
2. `dotnet publish`
3. `zip r CS690-FinalProject.zip *` to create zip of the executables
4. Create your version of release on Github `Release`

