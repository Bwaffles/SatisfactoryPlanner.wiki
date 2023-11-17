**Fly.io**

Can only deploy a single Dockerfile, can't use docker compose. 

1 Backend (API) Deployment through Dockerfile
1 Frontend (React SPA) Deployment through Dockerfile
1 Postgres database

Could use docker-compose to work locally, and thendo the deployment using the individual project docker files.
The downside of this is that I would have to use more of my free app slots and if I wanted to try out different
client apps it would mean more deployments.

**Firebase**

Potentially good for hosting the web app, but doesn't seem like it is right for hosting the api.

