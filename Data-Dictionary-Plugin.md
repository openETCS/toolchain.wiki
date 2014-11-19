## Description
This plugin contains the data dictionary plugin which contains data stuctures, variables, messages, etc. from the ETCS System Requirements Specificaiton (SRS). The plugin registers a SysML model, which contains the information from the SRS. After import, the SysML model is available as a SysML library.

## Plugins
The plugin consists of the following parts:
<pre>
org.openetcs.datadictionary
org.openetcs.datadictionary.feature
</pre>

## Usage
To use the plugin, right click on the SysML model from the Papyrus model explorer and select `Import > Import Registered Package`. The select `openETCSDataDictionary`.

![][datadictionary]

## Transformation
There is a standalone application that generates the `.uml` file from the Bitwalker XML files. The tool `org.openetcs.datadictionary.transform` can be found in the standalone folder of this repository. To generate the `.uml` file just execute it as a standalone Java application. The generated `.uml` file is saved into the `/generated` folder.

## Links
* [Development Page](Data-Dictionary-Plugin-Development)
* [Data Dictionary Specification Page](Data-Dictionary-Design-Specification)
* [Original Proposal](Integration-of-Data-Dictionary-into-Papyrus)
* [D2.4 OpenETCS Methods: Definition of the methods used to perform the formal description](https://github.com/openETCS/requirements/blob/master/D2.4/D2_4.pdf)
* https://github.com/openETCS/toolchain/tree/master/tool/bundles/org.openetcs.datadictionary
* https://github.com/openETCS/toolchain/tree/master/tool/bundles/org.openetcs.datadictionary.feature
* https://github.com/openETCS/toolchain/tree/master/tool/standalone/org.openetcs.datadictionary.transform

[datadictionary]: https://raw.github.com/wiki/openetcs/toolchain/images/data-dictionary.png "Data Dictionary selection"
