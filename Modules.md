# Overview

## Data ownership

Each module owns its own data much like a microservice. It's able to set up any kind of data store that it wants: csv files, nosql db, relational db etc. So far I found that a PostgreSQL database suited my needs just fine as well as being simpler and cheaper to maintain and deploy. To not be a hypocrite about the "own its own data" line earlier, each module does share the same database, however they have their own schemas. Each module gets a new schema for its data and isn't allowed to put tables in other schemas, or modify any of its data.

One con with this approach is that there is technically nothing stopping any of the modules from being able to deep their feet in another module's schema since they're already in the database. An interesting idea could be to create separate users for each module's database connection with permissions only for its own schema. 