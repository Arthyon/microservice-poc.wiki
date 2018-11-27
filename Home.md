This documentation can be used as a reference when using/testing the PoC.
The intention is to create a streamlined developer workflow in a microservice environment. 

For more information, check out the Explanations-section in the sidebar.

# Developer workflow

Starting development:

- `docker-compose up -d` or `docker-compose up` to run either in detached mode or not.

Changing a node-service without adding new dependencies to package.json:

- Make your changes
- `docker-compose restart <servicename>`

Changing a node-service that adds a new dependency

- Make your changes
- `docker-compose down` or Ctrl+C (depending on if in detached mode)
- `docker-compose build <servicename>`
- `docker-compose up`

Changing a .Net-service without adding new nuget-packages:

- Make your changes
- App will hot reload

Changing a .Net-service that adds new nuget-packages:

- Make your changes
- `docker-compose down` or Ctrl+C (depending on if in detached mode)
- `docker-compose build <servicename>`
- `docker-compose up`

Adding a new service:

- `docker-compose down` or Ctrl+C (depending on if in detached mode)
- Add the new service (using scaffolding?)
- Add a corresponding entry to docker-compose.yml and docker-compose.override.yml
- Add an entry to gateway/ocelot.json
- `docker-compose build gateway`
- `docker-compose up`




