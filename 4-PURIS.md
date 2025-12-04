## Description

Get started with the FOSS application for supply reliability. Today, you'll learn how to feed data into the system and how to use it.

If you're fast, you can start working on deploying puris with the Umbrella Helm Chart.

## Responsible, Contact Person

- **Tom Meyer** *Fraunhofer ISST, Co-Lead Expert Group PURIS*
- **Haydar Qarawlus** *Product Owner Data Space Participation, Fraunhofer ISST*
- **Ernst Schrewe** *Fraunhofer ISST, Top Contributor PURIS FOSS Plattform Basis*

## Prerequisites/Requirements

The following tools **MUST **be installed to participate: **NONE**

To perform the extra tasks, the following tools **MUST** be installed:

- [Bruno client](https://www.usebruno.com/downloads) (Postman alternative)

*Note: When performing extra tasks, we recommend a linux based operating system. This may also be run in the virtual machine.*

## Challenges

Imagine you're a company in manufacturing that plays its part in the supply network: 

- your customers order goods
- you source goods required to fulfill the order
- you produce the ordered goods
- you ship the goods / your customer picks them up

In today's challenge we provide prepared instances for two supply chains:

You'll use PURIS FOSS (or bruno) to do the following: 

1. Setup master data (MAD) in a puris instance we provide to you
2. Setup operational data (stocks, demands, delivery information, production plans) for your customer and supplier
3. Request information from your partners
4. Add-On try to deploy the PURIS FOSS chart within the [Eclipse Tractus-X Umbrella Helm Chart](https://github.com/eclipse-tractusx/tractus-x-umbrella).

***Please Note: Further instructions will follow providing the information for the applications.***

## Scenario

<img width="1834" height="962" alt="image" src="https://github.com/user-attachments/assets/85705f39-c3f6-4085-96fd-5ad1da8b92cc" />

### Participants

You will get one of the participants depending on the number of participants.

| NAME    | BPNL             | SITES            | ADDRESSES        | Difficulty |
| ------- | ---------------- | ---------------- | ---------------- | ---------- |
| Atlas   | BPNL000000000065 | BPNS0000000000WN | BPNA00000000084C | Easy+      |
| Belfast | BPNL00000000015G | BPNS0000000001VY | BPNA00000000093N | Hard       |
| Ceres   | BPNL00000000043D | BPNS0000000004TV | BPNA000000000C1K | Normal+    |
| Delta   | BPNL00000000061Z | BPNS0000000006SH | BPNA00000003B0Q0 | Easy+      |
| Bristol | BPNL00000000024R | BPNS0000000002V9 | BPNA000000000A2Y | Normal+    |
| Cirrus  | BPNL00000000052O | BPNS0000000005T6 | BPNA000000000D0V | Easy       |
| Caucho  | BPNL00000000071A | BPNS0000000007RS | BPNA000000000FYS | Normal     |
| Dione   | BPNL000000000342 | BPNS0000000003UK | BPNA000000000B29 | Easy       |

Table 1: *Overview of Participants*

> [!tip]
>
> Find the [Case Data here](https://github.com/eclipse-tractusx/eclipse-tractusx.github.io/wiki/PURIS-Case-Data)

### Relevant URLs

The services follow a given name scheme. The naming scheme relevant for you can be seen in Table 2.

> [!warning]
>
> When adding a partners edc url, PLEASE APPEND THE PATH `api/v1/dsp`.
>

| NAME    | EDC (Connector) DSP URL                           | PURIS (Frontend) URL                           | PURIS (Backend) URL                                    | Login-Mail (Frontend) |
| ------- | ------------------------------------------------- | ---------------------------------------------- | ------------------------------------------------------ | --------------------- |
| Atlas   | `https://edc-atlas.etx.isst.fraunhofer.de`        | `https://puris-atlas.etx.isst.fraunhofer.de`   | `https://puris-backend-atlas.etx.isst.fraunhofer.de`   | atlas@etx.de          |
| Belfast | **`https://edc-belfast2.etx.isst.fraunhofer.de**` | `https://puris-belfast.etx.isst.fraunhofer.de` | `https://puris-backend-belfast.etx.isst.fraunhofer.de` | belfast@etx.de        |
| Ceres   | `https://edc-ceres.etx.isst.fraunhofer.de`        | `https://puris-ceres.etx.isst.fraunhofer.de`   | `https://puris-backend-ceres.etx.isst.fraunhofer.de`   | ceres@etx.de          |
| Delta   | `https://edc-delta.etx.isst.fraunhofer.de`        | `https://puris-delta.etx.isst.fraunhofer.de`   | `https://puris-backend-delta.etx.isst.fraunhofer.de`   | delta@etx.de          |
| Bristol | `https://edc-bristol.etx.isst.fraunhofer.de`      | `https://puris-bristol.etx.isst.fraunhofer.de` | `https://puris-backend-bristol.etx.isst.fraunhofer.de` | bristol@etx.de        |
| Cirrus  | `https://edc-cirrus.etx.isst.fraunhofer.de`       | `https://puris-cirrus.etx.isst.fraunhofer.de`  | `https://puris-backend-cirrus.etx.isst.fraunhofer.de`  | cirrus@etx.de         |
| Caucho  | `https://edc-caucho.etx.isst.fraunhofer.de`       | `https://puris-caucho.etx.isst.fraunhofer.de`  | `https://puris-backend-caucho.etx.isst.fraunhofer.de`  | caucho@etx.de         |
| Dione   | `https://edc-dione.etx.isst.fraunhofer.de`        | `https://puris-dione.etx.isst.fraunhofer.de`   | `https://puris-backend-dione.etx.isst.fraunhofer.de`   | dione@etx.de          |

Table 2: *Overview of Participants relevant URLs*

> [!tip]
>
> - Always start with a get and hover over the variables before creating (posting).
> - **ORDER MATTERS DURING SETUP**: If the customer role created data first it makes sense to align with the supplier. Then retrigger information exchange from customer perspective and after finishing that refresh from supplier perspective.
> - If you're using the Bruno collection, the PURIS backend hosts a swager-ui at `{{base-url}}/catena/swagger-ui/index.html`.
>

## Credentials

| NAME    | EDC & PURIS Backend Credential | PURIS Frontend Login-Mail | PURIS Frontend Password |
| ------- | ------------------------------ | ------------------------- |------------------------ |
| Atlas   | `atlas-p4ssw0rd`               | atlas@etx.de              | Atlas@etx-cd123         |
| Belfast | `belfast-p4ssw0rd`             | belfast@etx.de            | Belfast@etx-cd123       |
| Ceres   | `ceres-p4ssw0rd`               | ceres@etx.de              | Ceres@etx-cd123         |
| Delta   | `delta-p4ssw0rd`               | delta@etx.de              | Delta@etx-cd123         |
| Bristol | `bristol-p4ssw0rd`             | bristol@etx.de            | Bristol@etx-cd123       |
| Cirrus  | `cirrus-p4ssw0rd`              | cirrus@etx.de             | Cirrus@etx-cd123        |
| Caucho  | `caucho-p4ssw0rd`              | caucho@etx.de             | Caucho@etx-cd123        |
| Dione   | `dione-p4ssw0rd`               | dione@etx.de              | Dione@etx-cd123         |

Table 3: *Overview of Credentials*

## Getting Started

> [!note]
>
> Passwords are distributed onsite!
>

You're now performing the Setup as a company admin. You'll need to do the following:

- Setup Master Data (Material, Partner, Material Partner Relationship)
- Provide Data (Manually via Materials dialog, via Bruno or via Excel Upload)

If you're using the application, follow the [User Guide](https://github.com/eclipse-tractusx/puris/blob/5.0.0/docs/user/User_Guide.md) (you find it also in the application). You can login via frontend url (see `table 2`) or via our [portal (https://portal.etx.isst.fraunhofer.de)](https://portal.etx.isst.fraunhofer.de) using the company name and the login mail.

If you're using the application, follow the [User Guide](https://github.com/eclipse-tractusx/puris/blob/5.0.0/docs/user/User_Guide.md) (you find it also in the application).

<img width="960" height="499" alt="image" src="https://github.com/user-attachments/assets/90529131-4aef-4480-a974-3970017324af" />

If you're using bruno, start as follows:

1. Clone the [repository](https://github.com/eclipse-tractusx/puris)
2. Navigate to `etx-community-days` ([this folder](https://github.com/eclipse-tractusx/puris/blob/main/etx-community-days))
  - Find the data for your partner in CASE_DATA.md
  - Find tasks & help in TASKS.md
3. **OPEN** the bruno collection by selecting the folder above it

![image](https://github.com/user-attachments/assets/0cc63cdd-c879-4e6d-b127-50651eee1779)

## Downloads and Useful Links

- [PURIS FOSS](https://github.com/eclipse-tractusx/puris/)
- [Bruno client](https://www.usebruno.com/downloads)