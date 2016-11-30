# Getting the Project Locally
- Install the latest .NET Core version (1.0.0-preview2-1-003177 at time of writing).
    - Verify by running the command `dotnet --version` in a command prompt.
- Clone the project from this GitHub repo and open it in Visual Studio 2015.

# Project Overview
The following ER diagram describes the object relationships for this project:

![missing!](https://github.com/osu-cass/DotNetCoreTraining/wiki/images/ermodel.jpg)

- Begin by creating models which will be used to generate the database.
    - These models are to be added to `Dal / Models`. The `Room` model has been partially created for you.

### Generating a Database
Open a command prompt in the `Dal` directory of the project and run the following commands:
`dotnet ef --startup-project ../Web migrations add migration_v1`

`dotnet ef --startup-project ../Web database update`

### Project Requirements
- a CRUD page for each entity (Room, Department, Person, Role)
