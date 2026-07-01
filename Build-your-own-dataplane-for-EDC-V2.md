## Description

In this workshop, we will explore what's available open source to support developers in connecting their applications via the new Data Plane Signaling protocol, and try out the Siglet hands-on as one way of doing so.

## Responsible, Contact Person

- **Ronja Quensel** *Software Developer, Fraunhofer ISST*

## Prerequisites/Requirements

- Java 17+
- [Docker](https://docs.docker.com/engine/install/)
- [KinD](https://kind.sigs.k8s.io/docs/user/quick-start/)
- [kubectl](https://kubernetes.io/docs/tasks/tools/)
- [Helm](https://helm.sh/docs/intro/install/) (for Traefik installation)
- a POSIX compliant shell (bash, zsh, ...)
- [Node.js](https://nodejs.org/en/download)/[npm](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm) (for running npx/the Bruno CLI)
- [Bruno](https://www.usebruno.com/downloads)
- [optional] a Kubernetes monitoring tool like [k9s](https://k9scli.io/topics/install/) or [Lens](https://docs.k8slens.dev/k8slens/getting-started/install-lens/)

If you are planning to use a Windows laptop for participating in the Workshop, using a Linux VM or WSL is highly recommended.

## Challenges -> Description

In this workshop, you will...

1. run an end-to-end data transfer using a Tractus-X EDC control plane with Data Plane Signaling support and the Siglet 
2. connect different backend applications using a single Siglet instance
3. learn what is required to integrate your application with the Siglet

## Downloads and Useful Links

- Workshop repository: https://github.com/FraunhoferISST/tx-dataplane-workshop
- Data Plane Signaling specification: https://eclipse-dataplane-signaling.github.io/dataplane-signaling/HEAD/
- Data Plane Core project: https://github.com/eclipse-dataplane-core