## Description
This plugin contains the data dictionary plugin which contains data stuctures, variables, messages, etc. from the ETCS System Requirements Specificaiton (SRS). The plugin registers a UML model, which contains the information from the SRS. After registration, the UML model is available as a UML library.

## Plugins
The plugin consists of the following parts:
<pre>
org.openetcs.datadictionary
org.openetcs.datadictionary.feature
</pre>

## Usage
To use the plugin, right click on the SysML model from the Papyrus model explorer and select `Import > Import Registered Package`. The select `openETCSDataDictionary`.

![][datadictionary]

[datadictionary]: https://raw.github.com/wiki/openetcs/toolchain/images/data-dictionary.png "Data Dictionary selection"