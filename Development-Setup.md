# Prerequisites

## Install SDKs

* .NET 8 SDK
* .NET 6 SDK - the build project uses Nuke which depends on .NET 6

## node && npm

Currently using node v21.7.1. I'm installing it using nvm to more easily be able to switch versions and perform updates. It can be downloaded from https://github.com/coreybutler/nvm-windows/releases. Once downloaded, you just need to run `nvm install latest` and `nvm use latest`. This will set you up to be able to npm. No matter how you go about getting npm on your machine you need it for the dev build process to succeed.

In the future, I'd like to have the build script run the nvm commands to ensure everyone is using the same version, but will leave that as a future me problem.

## Nuke
You can build the project without the Nuke tool installed, but to run targets other than the default and to work with it from the command line you will need the tool installed. It seems to only work when installed globally `dotnet tool install nuke.globaltool --global`.

https://nuke.build/docs/getting-started/installation/

## Install Docker Desktop

You can install Docker Desktop following:

Install [Docker Desktop For Windows](https://docs.docker.com/docker-for-windows/install/)

## Configuration

### Docker Compose
Create a `.env` file in the `src` directory with the following values. These will be used in docker compose.

```
DB_USER=user_name
DB_PASSWORD=user_password
```

### API
Add user secrets to `SatisfactoryPlanner.API` project. These will be used when `Running the Development Environment` in Visual Studio.

```
{
  "ConnectionStrings": {
    "SatisfactoryPlanner": "Server=127.0.0.1:1401;User Id=user_name;Password=user_password;Database=satisfactory-planner;"
  }
}
```

### UI
Create a `.env` file under `src\UI\SatisfactoryPlanner.UI`.

```
REACT_APP_API_URL=http://localhost:55915/api
REACT_APP_API_REDIRECT_URL=http://localhost:3000/loginRedirect
REACT_APP_AUTH0_DOMAIN=The Domain of `Web App (React)` in Auth0
REACT_APP_AUTH0_CLIENT_ID=The Client ID of `Web App (React)` in Auth0
```

### Db Migrations (Optional)
When you want to run the DatabaseMigrator.Functions project you will need to add a file `local.settings.json` in the project folder. It should look something like this:

```
{
  "IsEncrypted": false,
  "Values": {
    "AzureWebJobsStorage": "UseDevelopmentStorage=true",
    "FUNCTIONS_WORKER_RUNTIME": "dotnet-isolated",
    "ConnectionString_Server": "Server=127.0.0.1:1401;User Id=user_name;Password=user_password",
    "ConnectionString_Database": "Server=127.0.0.1:1401;User Id=user_name;Password=PgD8GMoaBuser_password;Database=satisfactory-planner;"
  }
}
```

This is only required when running migrations through the azure functions app. Normally migrations are performed using the console app and are automatically performed during the app startup. This function app handles the migrations during deployment.

# Starting the Application
From the command line run 'Nuke StartApplication' and it will start all the services. The web app will start automatically in the browser when ready.

1. API 
   - Runs on `localhost:55915`
1. Web App
   - Runs on `localhost:3000` and will open in the browser
1. Database
   - Runs container 'db' on port `1401`
     - `db-migrator` is run once to apply migrations
   - A new instance of the database is created every time with all the migrations. Your custom data will be wiped out every time, however since the users accounts are managed externally you can just use your same login credentials which will trigger the create user process.
   - You can connect to this db instance through pgAdmin to run selects

# Running Development Environment

In `Visual Studio`, set the start up project to the `_build` project. Now when you hit F5 it will run the build console application which runs the default Nuke build. The default build is set to `StartDevelopmentEnvironment` which will compile and run all the necessary components to work on the project.

There are 3 main components:

1. API 
   - Runs on `localhost:55915` and will open swagger in the browser
   - Has hot reload on so you can edit files without needing to rebuild
1. Web App
   - Runs on `localhost:3000` and will open in the browser
   - Has hot reload on so you can edit files without needing to rebuild
1. Database
   - Runs docker project 'satisfactory-planner':
     - Runs container 'db' on port `1401`
     - `db-migrator` is run once to apply migrations
   - A new instance of the database is created every time with all the migrations. Your custom data will be wiped out every time, however since the users accounts are managed externally you can just use your same login credentials which will trigger the create user process.
   - You can connect to this db instance through pgAdmin to run selects

# Troubleshooting

If you get an error trying to start the API like this

```
D | StartDevelopmentEnvi | fail: Microsoft.Extensions.Hosting.Internal.Host[11]
D | StartDevelopmentEnvi |       Hosting failed to start
D | StartDevelopmentEnvi |       System.IO.IOException: Failed to bind to address http://localhost:55915.
```

From command prompt as an admin, run `net stop hns && net start hns`. This seems to solve the problem, although I'm not sure what's causing it. It's happened to me a few times and far as I can tell there's no process running on that port. Restarting the PC also seems to solve it.

https://stackoverflow.com/questions/10461257/an-attempt-was-made-to-access-a-socket-in-a-way-forbidden-by-its-access-permissi