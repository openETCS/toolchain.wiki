# Proposal

This page describes a proposal to integrate the Data Dictionary into Papyrus. The main design descisions are to use as much as possible standard technologies and languages like UML. The rational behind this idea is to allow great reuse of artifact created within openETCS and not to lock-in created artifacts within the openETCS toolchain. As a side effect, there is less development to do.

## Integration of the Data Dictionary

The Data Dictionary contain information from the SRS that should be shared between all created modeling artifacts. A way to make such shared data available is to create a UML package which contains all the information of the Data Dictionary. A SysML Model could import such a UML package `<PackageImport>` and then allows to reuse all the contents of the Data Dictionary.

This approach is already used in Eclipse to make primitive types of Java, Ecore, SysML, and XML available. 

### Pros
+ Use of standard UML mechanisms makes it easier to use the artifacts with other tools e.g. other UML Modeler
+ Checks can be easily written to to ensure for example that only data types from the Data Dictionary are used
+ Editor for the Data Dictionary already exists (Papyrus) and new entries can easily be added (Project members have already experience with Papyrus modelling)

### Cons
- Probably not every aspect can be described with plain UML, however a profile could be created, which adds missing information (e.g. value range)

## How does a UML Library in Papyrus looks like

The following screenshots show how an integration of a UML Library would look like. Just ignore that the library is called ClassicalBPrimitiveType and imagine something like EtcsDataDictionary ;) 
![][library]

The imported types can easily be selected as shown in the following figure
![][selection]

## General flow

The following image shows how the workflow could look like

![][flow]


## What has to be done?
+ Define a mappging between Bitwalker Data and UML elements
+ Create a transformation from Bitwalker XML to UML model
+ Create a plugin that registers a UML model as an UML library


[library]: https://raw.github.com/wiki/astante/openetcs-sysml-to-b/images/openetcs-library-small.png "Library selection"

[selection]: https://raw.github.com/wiki/astante/openetcs-sysml-to-b/images/openetcs-selection-small.png "Import selection"

[flow]: https://raw.github.com/wiki/astante/openetcs-sysml-to-b/images/openetcs-flow-datadictionary.png
