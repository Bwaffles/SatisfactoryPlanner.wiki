# Overview

In Visual Studio, set the start up project to the `_build` project. Now when you hit F5 it will run the build console application which runs the default Nuke build. The default build is set to `StartDevelopmentEnvironment` which will compile and run all the necessary components to work on the project.

There are 3 main components:

1. API 
   - Runs on `localhost:55915` and will open swagger in the browser
   - Has hot reload on so you can edit files without needing to rebuild
1. Web App
   - Runs on `localhost:3000` and will open in the browser
   - Has hot reload on so you can edit files without needing to rebuild
1. Database
   - Runs in docker container 'satisfactory-planner-development-db' on port `1401`
   - A new instance of the database is created every time with all the migrations. Your custom data will be wiped out every time, however since the users accounts are managed externally you can just use your same login credentials which will trigger the create user process.
   - You can connect to this db instance through pgAdmin to run selects