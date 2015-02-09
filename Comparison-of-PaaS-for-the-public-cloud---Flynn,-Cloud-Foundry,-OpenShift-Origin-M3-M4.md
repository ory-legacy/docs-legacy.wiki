## Flynn

Flynn aims to enable developers to push code via git into a remote container (which results in an app), which is served to the target audience. Apps can be scaled easily by increasing the number of containers in which the app runs. Services like MySQL or RabbitMQ are resolved and bound to the app. Flynn feels like Cloud Foundry, but is fully written in Go, uses the Docker standard for containerization and is based on the Google Omega Paper (which led to Google’s Kubernetes). I did not find out yet what exactly the differences between Kubernetes and Flynn are and why Flynn doesn’t integrate Kubernetes.

Flynn is under heavy development:

> Many Flynn components are currently prototypes and are expected to change substantially in the coming months. These include Flynn’s RPC system, container management, and all APIs. Users are cautioned against investing resources into integration with these features before long term stability can be assured

There is no further information on Service Binding and there are no example services available:

> After Flynn is ready for production, development will focus on appliances for major open source databases, operator tooling, log aggregation, user ACLs, and diagnostic tools.

Many of the cool features that Cloud Foundry offers are focus of later development:

> Lots of other new features are coming, too. Log aggregation, metrics, faster builds, multi datacenter support, and more.

In my opinion, Flynn could be the next Cloud Foundry, but it will need time to get there. It is currently unsuitable for investing resources into using it.

Currently, there is no open source web ui for Flynn.

To run an app in flynn, it must be 12factor compliant (stateless!).

I could not find a roadmap or release date for flynn.

## Cloud Foundry

Cloud Foundry aims to enable developers to push code into a remote container (which results in an app), which is served to the target audience. Apps can be scaled easily by increasing the number of containers in which the app runs. A round robin based routing balances traffic between these containers.

Services are created by a Service Broker, who implements the Service Broker API. When a new MySQL database is created, the Service Broker tells the MySQL Service Broker to create a new database and new credentials and passes those back to the application, which the service is bound to.

How a service is operated does not concern Cloud Foundry. You could create your own MySQL cluster, user AWS ClearDB or Googles BigTable.

Red Hat did not join the Cloud Foundry Foundation, which manages the future of Cloud Foundry and has big players like IBM. Red Hat explained that they believe, that Cloud Foundry made the wrong choices by not integrating Docker to late and not using Kubernetes but instead writing their own Docker Management called Diego (which is still in development). [Source](https://blog.openshift.com/chose-not-join-cloud-foundry-foundation-recommendations-2015/)

Currently, there is no open source web ui for Cloud Foundry but I heard rumors that a team in Zürich are working on one which will be available for the public soon.

To run an app in Cloud Foundry, it must be 12factor compliant (stateless!).

## OpenShift Origin M3

OSO M3 aims to enable developers to push code into a remote container (which results in an app), which is served to the target audience. Apps can be scaled easily by increasing the number of containers in which the app runs. I have not found out yet, how stateful apps are scaled. OpenShift does not require 12factor apps.

Services (like MySQL or MongoDB) are created in „subcontainers“ which belong to exactly one app. The app „login.example.com“ could have one MySQL server as a backend service and the app „shoppingcart.example.com“ must have another MySQL server. You can not tie one MySQL server to multiple apps! To do that, you would have to create a public-facing mysql proxy running on something like „mysql.example.com“ and connect you apps „login“ and „shoppingcart“ to „mysql.example.com“. This is a major disadvantage to Cloud Foundry and greatly increases difficulty in deploying micro-service based apps.

OSO M3 comes boxed with a neat web ui.

## OpenShift Origin M4

OSO M4 has the same aims like M3 does but comes bundled with Docker and Kubernetes. Additionally the service constrain has been removed. OSO M4 is currently under heavy development and not ready for production yet. At this time, no web UI is present and there is very little documentation. According to public announcements, OSO M4 is going to be released in late 2015.

## OpenStack

OpenStack runs on baremetal and is not suitable for usage in public clouds like AWS or Google Cloud.