# Getting the Project
Clone the project from this GitHub repo and open it in Visual Studio 2015.

# Project Overview
The following ER diagram describes the object relationships for this project:
![missing!](https://github.com/osu-cass/DotNetCoreTraining/wiki/images/ermodel.png)

- Begin by creating models which will be used to generate the database.
    - These models are to be added to `Dal / Models`. The `Room` model has been partially created for you.

### Generating a Database
Open a command prompt in the `Dal` directory of the project and run the following commands:
`dotnet ef --startup-project ../Web migrations add migration_v1`
`dotnet ef --startup-project ../Web database update`

