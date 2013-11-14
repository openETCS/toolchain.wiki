There will be one top-level Eclipse project that defines the openETCS tool, using the following artefacts:

    org.openetcs.releng.product - the name of the top-level project
    openetcs.target - a target definition containing all required components
    openetcs.product - a product definition for building the tool

Components will follow the following convention:
* The component name as a unique identifier (e.g. DataDictionary, without a space and uppercase)
* The package name below open.openetcs (same as above, but all lowercase)
* The Namespace URI in the Ecore model (e.g. http://openetcs.org/schema/<package name>

The other projects are organized and named like typical Eclipse/EMF projects. For instance, for the DataDictionary Component, there would be the following projects:

    org.openetcs.datadictionary.feature
    org.openetcs.datadictionary.model
    org.openetcs.datadictionary.edit
    org.openetcs.datadictionary.editor
    org.openetcs.datadictionary.test 
