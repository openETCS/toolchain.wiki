This document specifies the data dictionary feature of the openETCS tool.  This wiki page is intended to be only an interim solution.  Eventually, it will be replaced by a proper document that allows traceability (Latex, ReqIF, etc.)

## Stakeholders

Stakeholder | Representative
------------|---------------
Development | Cecile, Jonas
SSRS        | Bernd
V&V         | Marc
Modeling    | Uwe

## Data Model

The data model will be managed as an Ecore model.

### Existing Models

* [Data Dictionary Requirements from V&V](https://github.com/openETCS/validation/wiki/Verification-Artifacts-Styleguide#data-dictionary)
* [Bitwalker-generated Data Dictionary](https://github.com/openETCS/validation/blob/master/Artifacts/Subset-026-7_XML/Subset026_7/SubsetFromWord/SubSet026_7.xml) ([Schema](https://github.com/openETCS/validation/blob/master/Artifacts/Subset-026-7_XML/Subset026_7/SubsetFromWord/Subset_Att_26_7.xsd))
* [Data Model](https://github.com/openETCS/toolchain/tree/master/T7.2/DataModel) initial proposition provided to the evaluation of secondary toolchain. These elements have been used for the SRS analysis and going to be added in the WP2 deliverable D2.4. Pdf file is the last reference in a presentation understandable by everybody. An Ecore model is available [here](https://github.com/openETCS/requirements/tree/master/D2.4/DataModel), with a [graphical diagram.](https://github.com/openETCS/requirements/blob/master/D2.4/DataModel/DataModel.png)


### Schema

**Question:** Shall we use the schema implied by the Bitwalker Script, or shall we create a new one?  looking at the schema, it is very likely to change.  It would be nice to use a new schema that follows the EMF persistence scheme.

## TODO

* The most important task is to create a schema that everybody is happy with.
* This will almost certainly trigger the definition of interfaces to other features (e.g. functions).
* Later, we will define use cases that will form the foundation of an implementation
* A prototypical implementation may be provided very quickly, using the EMF default editors.
