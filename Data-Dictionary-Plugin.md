## Description
This plugin contains the data dictionary plugin which contains data stuctures, variables, messages, etc. from the ETCS System Requirements Specificaiton (SRS). The plugin registers a SysML model, which contains the information from the SRS. After import, the SysML model is available as a SysML library.

## Plugins
The plugin consists of the following parts:
<pre>
org.openetcs.datadictionary
org.openetcs.datadictionary.feature
</pre>

## Usage

**DEPRECATED no used**

To use the plugin, right click on the SysML model from the Papyrus model explorer and select `Import > Import Registered Package`. The select `openETCSDataDictionary`.

![][datadictionary]

## Transformation
There are standalone plugins that generate a Papyrus project containing the data dictionary SysML model file from the Bitwalker XML files. The tools are 
* `org.openetcs.datadictionary.transform` which implements the transformation;
* `org.openetcs.datadictionary.transform.ui`  which provides a UI to select models and run the transformation.

These plugins can be found in the standalone folder of this repository. To generate the Project add the plugins to `org.openetcs.datadictionary.feature`, launch the OpenETCS tool, and use the tool bar button or data dictionary menu. The project will be created in the workspace.

## Links
* [Development Page](Data-Dictionary-Plugin-Development)
* [Data Dictionary Specification Page](Data-Dictionary-Design-Specification)
* [Original Proposal](Integration-of-Data-Dictionary-into-Papyrus)
* [D2.4 OpenETCS Methods: Definition of the methods used to perform the formal description](https://github.com/openETCS/requirements/blob/master/D2.4/D2_4.pdf)
* https://github.com/openETCS/toolchain/tree/master/tool/bundles/org.openetcs.datadictionary
* https://github.com/openETCS/toolchain/tree/master/tool/bundles/org.openetcs.datadictionary.feature
* https://github.com/openETCS/toolchain/tree/master/tool/standalone/org.openetcs.datadictionary.transform

[datadictionary]: https://raw.github.com/wiki/openetcs/toolchain/images/data-dictionary.png "Data Dictionary selection"
