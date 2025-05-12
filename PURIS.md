## Description

Get started with the FOSS application for supply reliability. Today, you'll learn how to feed data into the system and how to use it.

If you're fast, you can start working on deploying puris with the Umbrella Helm Chart.

## Responsible, Contact Person

- **Tom Meyer** *Fraunhofer ISST, Co-Lead Expert Group PURIS*
- **Haydar Qarawlus** *Product Owner Data Space Participation, Fraunhofer ISST*
- **Ernst Schrewe** *Fraunhofer ISST, Top Contributor PURIS FOSS Plattform Basis*

## Prerequisites/Requirements

The following tools **MUST **be installed to participate: 

- [Bruno client](https://www.usebruno.com/downloads) (Postman alternative)

To perform the extra tasks, the following tools **MUST** be installed:

- Local kubernetes cluster such as [kind](https://kind.sigs.k8s.io/docs/user/quick-start/) or [minikube](https://kubernetes.io/de/docs/tasks/tools/install-minikube/)
- [kubectl](https://kubernetes.io/de/docs/tasks/tools/)
- [helm](https://helm.sh/docs/intro/install/)
- [docker with docker compose](https://docs.docker.com/engine/install/)

*Note: We recommend a linux based operating system. This may also be run in the virtual machine.*

## Challenges

Imagine you're a company in manufacturing that plays its part in the supply network: 

- your customers order goods
- you source goods required to fulfill the order
- you produce the ordered goods
- you ship the goods / your customer picks them up

In today's challenge we provide prepared instances for two supply chains:

You'll use bruno to do the following: 

1. Setup master data (MAD) in a puris instance we provide to you
2. Setup operational data (stocks, demands, delivery information, production plans) for your customer and supplier
3. Request information from your partners
4. Add-On try to deploy the PURIS FOSS chart within the [Eclipse Tractus-X Umbrella Helm Chart](https://github.com/eclipse-tractusx/tractus-x-umbrella).

***Please Note: Further instructions will follow providing the information for the applications.***

## Downloads and Useful Links

- [PURIS FOSS](https://github.com/eclipse-tractusx/puris/)