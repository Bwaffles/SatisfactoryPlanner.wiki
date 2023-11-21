# Overview

This application uses a modular monolithic architecture style. The idea behind it is that the deployment is still in a single executable, but the code is logical separated into modules of distinct responsibility that are fully in control of their own architecture, services and design methodology.

**Why create a monolith?**

* Simplicity - The deployment of a single application is going to be much easier to get started with instead of having to deploy multiple APIs and  set up an API Gateway and all that goes along with it.
* Cost - If I can get this application running on production for little to no cost that's my priority. Many of the services I researched have free plans with few app slots so if I started to split my API into micro services I'd have to find a place to host all of them.
* Performance Scaling - This is a learning project for me, but it's also something I would personally like to use to replace my spreadsheet so scaling isn't something I'm worried about. With just a single person using it, the load shouldn't ever require me to scale up a particular process.
* Deployment Performance - Not concerned about having to build and deploy the entire application every time since the project is small enough that it only takes seconds. I can't even envision a future where it would take more than a few minutes.

So, knowing that I don't want to go down the microservices route what alternative is there? I read about the concept of a modular monolith which basically gives you the logical separation of a microservice without the physical separation. Let's say I had 4 microservices, if they want to talk to each other I'd have to make calls over the network because they are physically separated into different executables and I'd have to account for service availability. With a modular monolith you can think of a module as a microservice. It's in its own unit and is in control of how it's initialized and used by the outside. The benefit though is that if one of my modules needs to talk to another they can communicate in the same process because they've been deployed together. How the modules interact with each other will be covered more later.

# C4 Model
## C1 System Context
![C1 system context diagram](https://github.com/Bwaffles/SatisfactoryPlanner/blob/master/docs/C1%20SystemContext.png)

## C2 Satisfactory Planner Container
![C2 satisfactory planner container](https://github.com/Bwaffles/SatisfactoryPlanner/blob/master/docs/C2%20SatisfactoryPlannerContainer.png)
