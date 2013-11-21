This document specifies the Integration between Bitwalker Data and Papyurus.  This is a high-urgency issue for the SRS-Team.  Therefore, this design specification proposes a direct integration.  Later, we may switch to an indirect integration, via the data dictionary.  This work is driven by issue [#204](https://github.com/openETCS/toolchain/issues/204).

## Stakeholders

Stakeholder   | Representative
--------------|---------------
Development   | Michael Jastram (for now)
Modeling      | Uwe Steinke

## Data Model

Data [Bitwalker artefacts](https://github.com/openETCS/dataDictionary/tree/master/Artifacts) are available in C, ScadeStruct and XML.  It does not matter which one we use, we should use the one that is the easiest to parse (probably XML).

TODO: The Bitwalker data will be mapped to SysML elements.  This mapping has to be defined by the domain experts.

**Incremental Approach:**  The domain experts will provide us quickly with only one mapping (e.g. variables to blocks).  This allows us to get started with the implementation of the component's skeleton.  Once this is complete, the SRS team can explore the mapping and decide whether the component works correctly, in principle.  Then the complete mapping can subsequently be implemented.

## Major Use Cases

Actor | Description
----- | -----------
Modeler | Person doing SysML modeling
Administrator | Person with knowledge of the tool platform
System | The tool platform (when acting on its own)

ID | UC-Bitwalker-Data-Initial-Papyrus-Import
--- | ---------------
Description | Configure the importing of Bitwalker Data into a Papyrus Project.  This includes the initial import, as well as subsequent automated updates.
Actor | Administrator
Success Scenario | 1. The Administrator creates a configuration that connects the Bitwalker Data and the target Papyrus Project
 | 2. The Administrator tests the configuration, until it properly imports/updates the data in Papyrus.

ID | UC-Bitwalker-Data-Update-Papyrus
--- | ---------------
Description | Upon regenerating Bitwalker Data, the SysML Model must be updated.
Actor | System, triggered by changes in the Bitwalker data (?)
Success Scenario | 1. The System detects a change in the Bitwalker Data.
 | 2. The System invokes an update to the SysML Model, using the configuration created in UC-Bitwalker-Data-Initial-Papyrus-Import.

