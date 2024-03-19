## Omnisearch API Documentation
The official Omnisearch documentation, including fully detailed endpoints and data model descriptions, can be accessed [here](https://pages.github.tools.sap/Concur-T2-PLMB/omnisearch/).

## Environment
Omnisearch runs on a kubernetes cluster using kyma's service inside SAP's Business Technology Platform - BTP. The production workload runs on the `default` namespace of the production cluster.
To require access for production environment, please [Contact Us](#contact-us).

## Architecture
The Omnisearch application centralizes all canonical data stores through a central API for fetching data for Air, Car, Hotel, Places and Rail. 
The full architecture diagram and details is in the [AP Paper](https://github.concur.com/t2/architecture/tree/master/Content).

## How to consume Omnisearch

#### Consuming Omnisearch from Concur  
Generally speaking, there are two ways to consume `Omnisearch` from Concur:  
  1. going through the `CDS` layer;
  2. connecting through the `Service Mesh` layer.  

Our recommendation is that all verticals and products that have UI components should consume `Omnisearch` through the `CDS` layer.
On the other hand, platforms and back-end services should consume `Omnisearch` through the `Service Mesh` layer.

For all those cases it's necessary to use a `Concur JWT token`, and the authentication and authorization process will happen in the Service Mesh layer.
Also, the `Omnisearch` host in Service Mesh is `omnisearch` and [can be accessed here](https://github.concur.com/central-architecture/service-mesh/blob/master/config/omnisearch.yaml).

## Development

The Omnisearch application is written using [Golang](https://go.dev/) and is running over a modern Cloud-Native stack on top of a native Kubernetes cluster.

It is possible to run the application locally during the development process or for debug proposes. Check out the `Makefile` available in the project root folder.

#### Requirements

You must have installed in your machine the following dependencies:  
* Docker desktop
  * https://www.docker.com/products/docker-desktop/
* GoLang
  * https://go.dev/dl/

---
#### Build
```
make build-app-image
```

#### Test

To execute unit tests and get coverage report for each package:
```
make test
```

To execute the acceptance tests:  
```
make run-acceptance-tests
```

#### Deploy

The below command will consolidate the build and deploy process, when it builds, push and deploy the application in the Kyma cluster.
```
make deploy TARGET_NAMESPACE=<kubernetes-namespace>
```

## CI/CD
Azure Pipelines triggers a new build as soon as a new PR is created, and the status is reported to PR checks.\
Azure Pipelines are managed through Hyperspace Portal.\
When a PR is merged, it is created a new build with new steps for deployment and tests and, if every step pass, it will be deployed to Integration/Staging environments.\
To deploy to Production, you need to manually confirm in the `Manual Confirmation` step inside Azure.
> Important: Before deploying the services, keep in mind the [SDP](https://wiki.one.int.sap/wiki/display/CONRDT5/SDP) requirements


## Monitoring

### Notifications
Currently there are slack channels to notify the impacted services when some issue occurs with Grafana and New Relic
   * [Integration/Staging](https://sap.enterprise.slack.com/archives/C04ESQPL2KF)
   * [Production](https://sap.enterprise.slack.com/archives/C03TCGL1JTU)

There are also slack channels to notify the extractions from the vendor data sources to the canonical services
   * [Integration/Staging](https://sap.enterprise.slack.com/archives/C04GRG712JE)
   * [Production](https://sap.enterprise.slack.com/archives/C04FDH2RSV8)

---
### Synthetics checks
   * [Integration/Staging](https://one.newrelic.com/synthetics?account=2596260&duration=1800000&filters=%28name%20LIKE%20%27omnisearch%27%20OR%20id%20%3D%20%27omnisearch%27%20OR%20domainId%20%3D%20%27omnisearch%27%29&state=974c4d85-2948-e36a-556d-41b1767f581a)
   * [Production US2](https://one.newrelic.com/synthetics?account=3111936&duration=1800000&filters=%28name%20LIKE%20%27omnisearch%27%20OR%20id%20%3D%20%27omnisearch%27%20OR%20domainId%20%3D%20%27omnisearch%27%29&state=974c4d85-2948-e36a-556d-41b1767f581a)
   * [Production EU2](https://one.newrelic.com/synthetics?account=3111938&duration=1800000&filters=%28name%20LIKE%20%27omnisearch%27%20OR%20id%20%3D%20%27omnisearch%27%20OR%20domainId%20%3D%20%27omnisearch%27%29&state=974c4d85-2948-e36a-556d-41b1767f581a)

The above links will redirect to the New Relic's Synthetic Monitoring page, displaying all the synthetics for all the Omnisearch verticals

---

### Memory and CPU metrics
This metrics can be checked using grafana. 
   * Be sure that you are in the correct kubernetes context. To get the kubeconfig file, please [Contact Us](#contact-us).
   * Port-forward grafana service to your host: `kubectl port-forward service/grafana 8081:80 -n observability`
   * Access `localhost:8081` in your browser
   * Click on the "Search" option on the left menu
   * Select the desired dashboard you want to check
---
### Logs
The application logs can be checked using the Opensearch Cloud Logging Service.
   * Login to the Cloud Logging Service
     * [Production](https://dashboards-sf-a9966677-cec2-4331-a223-fc47952b5fb6.cls-04.cloud.logs.services.eu10.hana.ondemand.com/app/home#/)
     * [Integration/Staging](https://dashboards-sf-5b8b9974-4194-4a44-b760-8c93eddcdf58.cls-02.cloud.logs.services.eu10.hana.ondemand.com/app/home#/)
   * Click on the "Discover" option on the left menu
   * Change the index pattern to `logs-json-kyma`
   * Filter the application by `omnisearch`
   * Always check the time window on the top right corner, because the options on log browser helpers are displayed taking the time window in consideration.

## Contact Us
SAP Concur Travel Brazil — Content Team  
Content area distribution list: dl_6130f1d0a7ae7a0280e7d296@global.corp.sap  
Content ask-travel-places slack channel [here](https://sap.enterprise.slack.com/archives/CP0Q9PB53) \
Official Wiki page: https://wiki.one.int.sap/wiki/display/CONCTB/SAP+Concur+Development+Brazil  
