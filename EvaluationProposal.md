##Proposal
The **modelevaluation (is this a good name?)** project is a proposed open source project under the toolchain Container Project (WP3a).

This proposal is in the Project Proposal Phase (as defined in the openETCS Development Process) and is written to declare its intent and scope. We solicit additional participation and input from the openETCS community. Please send all feedback to this mailing list proposal@openetcs.com.

## Description
The goal of this project is to identify the modelling languages that could ﬁt the requirements associated to the speciﬁc needs of ETCS design and railway norms. Those needs will be deﬁned by the [requirements project](https://github.com/openetcs/requirements). Depending on recommendations, several languages may be necessary to handle the diﬀerent levels of abstraction of the whole design process.  For each candidate, a small subset of the ERTMS speciﬁcation will be modelled.  The languages may have to be adapted in the process. The identiﬁcation and deﬁnition will distinguish between wide-spectrum modelling languages suitable for a wide variety of modelling domains such as UML, SysML, B, and domain-speciﬁc languages (DSL) designed and optimised for application in a speciﬁc application domain only.  For wide-spectrum languages their metamodels1  will be analysed with respect to their expressive power and resulting adequateness for designing ERTMS models. For DSL candidates the associated meta-metamodels will be analysed with respect to their capabilities to support language extensions that may become necessary for novel releases of the ERTMS speciﬁcation the in the future. Since no language is universal (i.e. able to address all aspects of design needs) the proposed approach is likely to involve several modelling languages supporting diﬀerent viewpoints and working at diﬀerent levels of abstractions. With this kind of approach, we will need to check the compatibility of the semantics of the modelling languages that address overlapping viewpoints. There are two problems here. First, when dealing with a heterogeneous speciﬁcation, we need a common semantical basis to check the compatibility of the models.  More pragmatically, when we deal with two models (expressed in a diﬀerent language) that describe the same part of the system, we need to show that they are consistent with each other. Candidate languages will be subsequently evaluated against the requirements from WP2. If a suitable language is identiﬁed, but no partner steps up to model the prototype, it will not be considered.

## Scope
The experience with the tools will be recorded, and the tools will be evaluated against the
requirements from WP2.  In particular, the compliance of the candidate tools with respect to
EN50128 constraints will be investigated.

## Why openETCS?
The selection of model languages is a core requirement of the openETCS projects.

## Initial Contribution
**Are there already models you will initially bring into the model**

* Classical B model (Marielle Petit-Doche, Systerel)
* Event-B model (Matthias Güdemann, Systerel)
* Why3 model (David Mentré, Mitsubishi Electric R&D Centre)
* [ERTMSFormalSpecs](https://github.com/stanpinte/ERTMSFormalSpecs/) model, covering already 33% of Subset-026 (Laurent Ferier, Svitlana Lukicheva, Stanislas Pinte, ERTMS Solutions). note: ERTMSFormalSpecs already lives in its own github repository, and is also the subject of an OpenETCS project proposal. 

## Legal Issues
**Are there any legal issues? To be precise: do you own the work you want to contribute initially?**

* Classical B model and Event-B model: no legal issue. New code under EUPL v.1.1 developed for the project
* Why3 model: no legal issue. All code is licensed under EUPL v.1.1 and owned by MERCE
* ERTMSFormalSpecs model: No issue, as full code is under EUPL v.1.1

## Project Leads
**Who wants to take the lead on this?**

I (David Mentré) can take the lead if nobody else want.
* OK for Marielle Petit-Doche and Matthias Güdemann

## Committers
**Please add the missing information (see below)**

* Michael Jastram, Formal Mind
* Uwe Steinke, Siemens, GitHub: UweSteinkeFromSiemens
* Stanislas Pinte, ERTMS Solution
* Cyril Cornu, ALL4TEC
* Marielle Petit-Doche, Systerel, GitHub: MariellePetitDoche 
* Matthias Gudemann, Systerel, GitHub: MGudemann
* David Mentré, Mitsubishi Electric R&D Centre, MERCEmentre on GitHub
* Cecile Braunstein, Uni. Bremen
* Johannes Feuser, Uni. Bremen

The following individuals are proposed as initial committers to the project:

* Committer 1, Affiliation, Committer 1 is a committer on the *** project where he has made significant contributions over many years. S/he will be contribute to the *** functionality in this new project.
* Committer 2, Affiliation, Committer 2 has significant knowledge in the area of this project. S/he will contribute to the XXX functionality in this new project. 



We welcome additional committers and contributions.

## Mentors

The following members will mentor this project:
**I would propose the Klaus-Ruediger and me do mentoring for now. Anyone disagrees, or wants to it instead?**
* Klaus-Ruediger Hase (Deutsche Bahn)
* Jonas Helming (EclipseSource München)
* Proposed: Michael Jastram 

## Interested Parties
**Are there anymore interested parties?**
The following individuals, organisations, companies and projects have expressed interest in this project:
* Somebody, Affiliation
* Somebody else, Affiliation

## Project Scheduling
* Milestone 1 (Apr-13): Report on the candidate languages (sample model, evaluation
against requirements and evolution needed)
* Milestone 2 (May-13): Report on the ﬁnal language choice(s)