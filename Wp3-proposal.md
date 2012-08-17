For now, we'll host here the newly created WPs 3a (eventually WP7) and 3b

# WP3a
* WP1 start date: T0
* WP1 end date: T0+30

This Work Package will provide the formal model of the ETCS system, the source code of the ETCS software and the tool chain necessary to develop and verify them. Firstly, the tool chain will be defined and developed. This tool chain will enable to model the ETCS system from system specification to software specification and then to generate the code. Secondly, the ETCS system and software will be modelled / designed using this tool chain. The last step of the WP is the transformation of ETCS software formal model into software code.
The tool chain definition will benefit from other R&D projects and off-the-shelves tools. The semantics of the modelling languages shall be carefully studied.
The first goal of this WP is to identify sets of consistent languages and tools enabling the design of the system.

## T1: tool chain architecture analyses and recommendations

The first subtask is the tool chain architecture analyses and recommendations. This tool chain will encompass all description levels of the system design from holistic viewpoint to code generation. Specific attention shall be paid to the semantics and the traceability of each part of the chain. This task is composed of the following activities:

* Analyse requirement elicitation techniques in order to define a strategy to derive OpenETCS formal model requirements from ERTMS FRS/SRS.

* Identify/define the potential modelling languages: given that different levels of abstraction have to be addressed in the design phase, several languages may be necessary to handle all design phases. Here, the semantics of the languages is the key point; it shall be accurately adapted to the level of description required in each phase of the design.
* Identify the modelling tools architecture: these tools enable designers to model using the languages defined before. The interoperability of the tools is a key point to address traceability of the different models in the design process. Tools may already exist and may be used “off-the-shelves” or may be developed in the WP. As example, if a standard modelling language is selected such as UML/SysML, open tools already exists (Topcased); if a specific modelling language is needed, WP actors have to develop a grammar or meta model to develop such particular modelling tool.
* Identify potential verification tools with regard to modelling techniques; verification techniques shall be investigated.
* Analyse the code generation strategy.
* Analyse model transformation techniques and tools in order to refine the specification from one description level to another.
* Analyse schedulability tools.

The selection of the tool chain architecture will be done in the next task; this first task focuses on analyses of several consistent alternatives. Case studies will support the analyses of possible alternatives.

### Inputs:
* WP2 requirements.

### Outputs:
* A set of proposals for the architecture of the tool chain.

## T2: define and develop tool chain and the infrastructure

The second subtask defines and develops the tool chain and the infrastructure enabling its evolution and maintenance. First of all, a ‘make or reuse’ decision about the components of the tool chain has to be made. Then a common development infrastructure has to be defined or chosen in order to integrate all the tools (Eclipse like infrastructure). Finally, the subtask achieves the development and the integration of the tools. 

### Inputs:
* WP2 requirements
* WP3.T1 outputs

### Ouputs:
* Rationale for the “make or reuse” decisions
* OpenETCS Tool chain development plan
* OpenETCS Tool chain involving the infrastructure enabling its evolution and maintenance.

## Targets

Date | Milestone | Description
---- | ---- | ----
T0+6 | M3.1: Tool chain architecture definition and OpenETCS language definition | Set of proposals for the tool chain architecture (including requirement elicitation technique, modelling languages, modelling tools, transformation tools and V&V tools).
T0+9 | M3.2: OpenETCS tool chain development plan | Selection of a tool chain architecture; Development tasks description; Development tasks planning.
T0+15 | M3.3: OpenETCS tool chain infrastructure | Infrastructure of the OpenETCS tool chain including its documentation.
T0+36 | M3.4: OpenETCS tool chain | OpenETCS tool chain including its documentation.


# WP3b
* WP1 start date: T0
* WP1 end date: T0+30

This Work Package will provide the formal model of the ETCS system, the source code of the ETCS software and the tool chain necessary to develop and verify them. Firstly, the tool chain will be defined and developed. This tool chain will enable to model the ETCS system from system specification to software specification and then to generate the code. Secondly, the ETCS system and software will be modelled / designed using this tool chain. The last step of the WP is the transformation of ETCS software formal model into software code.
The tool chain definition will benefit from other R&D projects and off-the-shelves tools. The semantics of the modelling languages shall be carefully studied.
The first goal of this WP is to identify sets of consistent languages and tools enabling the design of the system.

## T3: modelling of ETCS specification and source code generation

The third subtask carries out the modelling of ETCS specification, the generation of OpenETCS source code and the specification of the API of the platform on which OpenETCS code runs (OpenETCS platform). Using the tool chain developed in the previous subtask, ETCS specifications will be modelled, then a functional decomposition will be carried out and finally the definition of the system architecture will lead to the specification of the API of OpenETCS platform and to the generation of OpenETCS source code. 

### Inputs:
* ETCS SRS specifications
* WP2 requirements
* OpenETCS tool chain
* Safety requirements.

### Outputs:

* Overall system model
* OpenETCS functional model
* OpenETCS architecture
* OpenETCS platform API
* OpenETCS source code


## Targets

Date | Milestone | Description
---- | ---- | ----
T0+6 | M3.5: System specification model | Model of the overall signalling system including ETCS.
T0+18 | M3.6: OpenETCS functional model | Models of the ETCS system specifications (SRS). 
T0+30 | M3.7: OpenETCS architecture description, OpenETCS platform API specification | The architecture model(s) of ETCS system.  Specification of the API of the platform on which OpenETCS code runs.
T0+36 | M3.8: OpenETCS source code | Onboard unit software code.
