# Project Details

This is a prototype shopping application that will allow users to login and go through a simulated checkout processs. There will also be an inventory management system that works with the storefront. Full production grade system will be built that includes thorough logging and tracing, high-availability, security, and backup will also be built into the architecture.

This is a portfolio project demonstrating a production ready microservices application on a multi-node Kubernetes cluster. Main goals are to have a fully functioning CI/CD workflow utilizing Github Actions and to keep all services isolated, including no share datastores between the services. 

Project will utilize several custom developed services for business logic. The application will also use a collection of services that will be hosted on the cluster including:
- cert-manager - tls management
- keycloak - JWT based authentication service
- hashicorp vault - secure and HA secret management
- CloudNative-PG - Kubernetes PostgreSQL operator
- NATS - interservice communication
- linkerd - service mesh management

Custom services that will be built include:
- Auth
- Shopping Cart
- Product Catalog
- Checkout
- Payment
- Notification
- User Profile
- Simulation

### Choice Rationale

#### cert-manager

cert-manager is an established project with strong Kubernetes support that helps automate the process of issuing and renewing TLS certificates.

#### keycloak

Keycloak is a self-hosted Identity provider that helps with user management and provides a mechanism for users to authorize and get JWT tokens to authenticate access to services. Keycloak provides a user-interface for management and also allows for multiple "realms", so user accounts between dev, uat, and prod can be isolated from each other. Keycloak also support authentication through third-party providers like Google or Facebook.

#### vault

A system to help manage secrets that the services will utilize. HashiCorp vault has strong Kubernetes support and can run in a high-availability configuration.

#### CloudNative-PG

Established solution to manage the deployment of PostgreSQL databases, allows HA and creates a primary and replicas and multiple roles to allow either read/write or read access to the database.

#### linkerd

Popular microservice mesh. Initial considerations were also given to Istio, but linkerd will be used initially due to its lower CPU and memory footprint. It appears linkerd will accomplish everything needed for this project. If there are issues, replacing with Istio should be a fairly painless process.

#### NATS

Messaging platform that support publish subscribe mechanism. 


### Microservice considerations

One of the concerns with a distributed systems like this is handling errors between services. An error in a downstream system could cause incorrect state between services and be hard to diagnose. The plan is to implemented a distributed transaction and saga system to allow the services to correct their state in the case of a downstream failure. 

For example, a checkout workflow will use an orchestration based saga, where a central orchestrator coordinates each step and issues compensating transactions on failure. Simple workflows like send confirmation emails will user choreography-based sagas.

This application will also utilize a circuit-breaking pattern through linkerd to prevent calls to systems that may be temporarily unavailable.

Communication that should be handled asynchronously will be handled with NATS and its pub/sub system. Synchronous service-to-service calls will be handled using gRPC.

### CI/CD

This project will utilize CI/CD and gitops using flux to deploy the application. There will be a dev, uat, and prod environments. The Dev environment will update automatically with pushes to the Github repo, and promotions to UAT and Prod will be controlled by PRs to the repo to update the used images in different environments. Flux will monitor the Github repos and push changes to the cluster environment when changes are detected.

Additionally PRs will trigger an ephemeral environment to be spun up for testing and verification. When the PR is closed, the ephemeral environment will be torn down.

### Simulation and Chaos service

There will be a service that will be constantly running to simulate load on the system and also provide a mechanism to either turn off services or simulate higher load to ensure the system responds appropriately to situations that may occur in a real production system.

### Observability

Observability will be achieved with a full LGTM stack - Prometheus for metrics, Grafana for visualization, Loki for logs, and Tempo for distributed tracing. All services will be instrumented with OpenTelemetry.
