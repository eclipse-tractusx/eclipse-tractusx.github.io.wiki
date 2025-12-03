## Description

Welcome to the DPP & Industry Core Hub workshop! In this session, you will learn how to upload a DPP submodel, transfer it to the DTR, and successfully exchange DPPs with others—all within the Industry Core Hub environment. You will also use the Connector and Discovery Services to enable secure data exchange and efficient discovery of assets across the dataspace.

## Responsible, Contact Person

- **Mathias Brunkow Moser** *Chief Software Architect, Catena-X Automotive Network e.V.*
- **Carlos Diez Rodriguez** *Dataspace Consultant, LKS Next*
- **Joseba Alvaro Hernandez** *Dataspace Consultant, LKS Next*

## Prerequisites/Requirements

- A laptop with browser!
- Lots of motivation!

TBD

## Challenges -> Description

### SECTION 1 — PROVIDER MODE (1 hour)

**Objective:** Participants learn how to create data (DPPs, Catalog Parts, Tariffs) as Providers.

---

#### 1.1 – Create a DPP with the Wizard *(Mandatory – Basic)*  
**Duration:** ~30 min  
**Purpose:** Ensure everyone can create a basic DPP using the guided wizard.

**Activities:**
- Quick refresher on DPP concepts.
- Step-by-step creation of a DPP using the wizard.
- Validate and save the DPP.
- Discuss common errors and best practices.

**Outcome:**  
Each participant has one valid DPP created with the wizard.

---

#### 1.2 – Create Tariffs (ICHUB – US Tariffs Information) *(Advanced / Optional if time)*  
**Duration:** ~30 min  
**Purpose:** Extend their Catalog Part with tariff information. (See `Industry Core Hub - Submodel Creator Guide` below)

**Activities:**
- Access the US Tariffs module (ICHUB).
- Add Tariff Information to an existing Catalog Part (in **DRAFT**).
- Validate the data and save changes.

**Outcome:**  
A Catalog Part enriched with Tariff data (draft stage).

---

### SECTION 2 — CONSUMER MODE (15 min)

**Objective:** Participants switch roles and learn how to consume data created by others.  
*(People who finish Section 1 early can start Section 2 immediately.)*

---

#### 2.1 – Consume DPP (Serialized Part)

**Activities:**
- Scan a QR code from another participant’s Serialized DPP.
- View and interpret the DPP details.

**Outcome:**  
Participants understand how Serialized DPPs are consumed and what data is visible.

---

#### 2.2 – Consume Tariff Data via Discovery

**Activities:**
- Add a Manufacturer ID in Discovery.
- Retrieve tariff information created by others.

**Outcome:**  
Participants can discover data shared by other companies and understand the relationship **Catalog Part ↔ Discovery ↔ Tariffs**.

---

### SECTION 3 — ADVANCED (45 min)

**Objective:** For participants who already understand the basics and consumption flow.  
Now they complete the full ecosystem workflow.

---

#### 3.1 – Create the DPP of a Car with Accumulated PCF (Catalog Part)

**Activities:**
- Create a Catalog Part for a car (OEM perspective).
- Accumulate PCF from component suppliers.
- Ensure the part is visible in Discovery.
- Share it with the instructor.

**Outcome:**  
A full OEM-style Catalog Part with accumulated PCF.


## Downloads and Useful Links

- [Industry Core Hub](https://github.com/eclipse-tractusx/industry-core-hub)
- [Industry Core Hub - Submodel Creator Guide](https://github.com/eclipse-tractusx/industry-core-hub/blob/main/docs/user/SUBMODEL_CREATOR_GUIDE.md)