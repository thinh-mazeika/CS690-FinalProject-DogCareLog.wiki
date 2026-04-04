This document is about how to replicate the development environment for this project.

### SDKs & Tools
* Install .NET SDK Version 10 from the official page [.NET SDK](https://dotnet.microsoft.com/en-us/download/visual-studio-sdks) or through packages in your linux distro
* Install Git from the official page Git [GIT](https://git-scm.com/)

### Clone the repository in your local
* Run the following command to clone it in your local
  * `git clone https://github.com/thinh-mazeika/CS690-FinalProject-DogCareLog.git`

### Testing
* Go into the solution folder
 * `cd DogLogProject`
* Run the test command
 * `dotnet test`
 * If you can see the tests passing, you successfully have the development environment.

### Running
* Go inside the project directory
  * `cd DogLogProject` CD into solution
  * `cd DogLog` CD into project
  * `dotnet run`

### Development
The repository is protected so you can not directly commit to the main branch. Please follow the steps to contribute to the project:
* Create a branch
* Do your changes
* Test locally and make sure they pass
* Commit/push your branch
* Create a pull request

### Making a release
* Inside the solution directory
  * `dotnet publish`
  * `zip -r DogLogProject.zip *` (For release v1.0.0) and `zip -r DogLogProjectV2.zip *`(For release v2.0.0) and `zip -r DogLogProjectV3.zip *` (For release v3.0.0) to create the zip file of the executables
* Create a new release in Github with the appropriate version number and notes

