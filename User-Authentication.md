Identity is managed through Auth0 because it's incredible easy to build a registration and login workflow in React and has strong support for integrating with my .NET Core Web API. 

I'm currently on the free tier which allows me up to 7,000 users which seems like more than enough. I get 1,000 machine to machine access tokens so if that means every 

## Development

**Tenant:** satisfactoryplanner-dev

### Web App Integration

* **Application:** Web App (React)
* **Settings > Application URIs:** These need to be changed to reflect the host and port where the web app is running. Right now it's localhost:3000.

### API Integration

* **Application:** API
* **APIs > Satisfactory Planner API on localhost:** Has the host and port where the API is running, on dev it's localhost:55915.

APIs

I've created an API 'Satisfactory Planner API' with an identifier of 'http://localhost:55915/api' which is the root url to my API.

# User Management

All user and password information is stored on Auth0. The only thing stored in the app db is the user id. Any user account changes need to be done through Auth0 apis. If you delete the app db on the development environment, the user account will still exist in in Auth0 so when you try to log in to the app with that account it will start the CreateUser workflow to set up the user account again.

# Roles

Currently all user authorization, including role management is handed in app. I don't want too much of my business logic pushed out into Auth0.