## Why should you join?
 
**Get a hands-on kickstart on modeling with SAMM and defining the data exchange standards in Tracus-X**


 
Are you a modeler?

Or you want to learn or at least get a first impression how modelling for Digital Twins works in practice?

The role of model stewards is crucial for the success of data exchange in dataspaces like [Catena-X](https://catena-x.net/) or the new projects in the context of Manufacturing-X, to mention only [Factory-X - The Digital Ecosystem ](https://factory-x.org/)as the biggest one. First thing to agree on is which data should be exchanged in which use case and what exactly is the meaning (= semantics) of the data being exchanged.

If you are interested then join this Tutorial at the [4th Tractus-X Community Days](https://arena2036.de/en/reader/fourth-eclipse-tractus-x-community-days).

We are offering beginners, and experienced model stewards a session on semantic modeling with SAMM and how to contribute to the semantic modeling process in Tractus-X. You will learn how to work with the Semantic Aspect Modeler an open source tool within the [Eclipse Foundation Top Level Project „Digital Twin“ ](https://projects.eclipse.org/projects/dt)driven by the [IDTA - Industrial Digital Twin Association](https://idtwin.org/).

## Responsible, Contact Person

- **Tomasz Jacewski** *Expert for Semantic Modelling, Bosch*
- **Rolf Bosse** *Member Technical Committee for Modelling in Catena-X e.V. and Lead CX-NEXT TAP3.2, Mercedes-Benz*
- **Lena Sauermann** *Member Digital Twin Expert Group, msg*
- **Markus Samarajiwa** *Subject Matter Expert Digital Twin, msg Industry Solution Consulting*
- **Johann Schuetz** *Senior Expert Standardization, Semantics Manager, Catena-X Automotive Network e.V.*
- **Birgit Boss** *Lead Technical Committee for Modelling in Catena-X e.V. and Lead Workgroup Open Technology in IDTA*

***

## Challenges -> Description

### Create Aspect Model and Submodel Template with [ESMF](https://github.com/eclipse-esmf)

1. Create your first aspect model using the Aspect Model Editor (AME). As an example we will be modeling the diagnostic trouble code list of a vehicle. A diagnostic trouble code (DTC) is a standardized error or warning code issued by different subsystems of a vehicle and can be used by a service technician to analyze any issues with a vehicle. The domain expert has given you the following description of the data.
* What you want to have is the _list_ of "diagnostic trouble codes" from the OBD system
* Each code comes with a timestamp
* Each code has three digits
* The first indicates the affected subsystem P=Powertrain    C=Chassis    U=Network    B=Body
* The next two are a fault code, where the first is between 0-3, the second between A-Z
* There is a time given when the DTC list of DTCs was cleared the last time
* …Yes, it also tells you (in hours) for how long the car was driven while at least one fault was present
2. Generate Submodel Template (SMT) from aspect model using ESMF CLI





***
### Prerequisites/Requirements

For the workshop you should download the editors and SDK beforehand

**Aspect Model Editor**

[ESMF Aspect Model Editor](https://github.com/eclipse-esmf/esmf-aspect-model-editor/releases)

**AASX Package Explorer** (only Windows, optional):

[AASX Package Explorer](https://github.com/eclipse-aaspe/package-explorer/releases/tag/v2025-03-25.alpha) - download [aasx-package-explorer.2025-03-25.alpha.zip](https://github.com/eclipse-aaspe/package-explorer/releases/download/v2025-03-25.alpha/aasx-package-explorer.2025-03-25.alpha.zip)

**ESMF CLI for Generation and Validation**

[ESMF SDK - samm-cli-2.9.6-windows-x86_64](https://github.com/eclipse-esmf/esmf-sdk/releases/tag/v2.9.6)

[ESMF SDK - samm-cli-2.9.6-linux*](https://github.com/eclipse-esmf/esmf-sdk/releases/tag/v2.9.6)

**AAS Test Engines for validation of Submodel Templates (optional)**

[Follow installation guide for AAS Test Engine](https://github.com/admin-shell-io/aas-test-engines)

**Download example models**


***

### Tipps and Tricks - Useful Links


**Create an aspect model** [Modeling with the Aspect Model Editor](https://eclipse-esmf.github.io/ame-guide/modeling/modeling.html)

**Import aspect model to AASX Package Explorer**

<span style="color:blue">
File→Import…→Import SAMM Aspect into Concept Descriptions…
</span>


<span style="padding:10px;background-color:#f0f0f0"> 
File→Import…→Import SAMM Aspect into Concept Descriptions…
</span>

Known restrictions: this file will not validate because it is using extensions for supporting aspect models
***

## More useful links

[ESMF](https://eclipse-esmf.github.io/esmf-documentation/index.html)

[SAMM AAS Mapping](https://eclipse-esmf.github.io/esmf-developer-guide/tooling-guide/java-aspect-tooling.html#mapping-aas)

[Specifications Asset Administration Shell](https://admin-shell-io.github.io/aas-specs-antora/)

## Slides from the Workshop

[Tractus-X CommunityDays Workshop.pdf](https://github.com/user-attachments/files/20798868/Tractus-X.CommunityDays.Workshop.pdf)

[Tractus-X Days 2025-05 AASX Package Explorer.pdf](https://github.com/user-attachments/files/20862325/Tractus-X.Days.2025-05.AASX.Package.Explorer.pdf)
