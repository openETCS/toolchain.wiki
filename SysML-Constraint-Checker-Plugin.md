Model Validation 
----------------

The SysML model must hold certain rules to be able to be correctly transformed to SCADE, Classical B, etc. In order to maintain these rules, the plugin contains a definition of constraints, utilizing the Eclipse Validation Framework. Violations will be highlight within the model via markers. To start the model valdation, right click on the SysML model in the Model Explorer and select `Validation > Select constraints and Validate model`. The followin constraints are currently included:

* All parameters and return values of Operations have an associated type
* All names are valid Classical B identifier
* All SysML Block names are unique within the model
* No NamedElement uses a reserved Classical B keyword

Usage
-----
Right click on the SysML model in the Model Explorer and select `Validation > Select constraints and Validate model`. The following pop-up appears where certain constraints can be selected to validated the model.
![][interface]

Results
-------
After the validation is finished, markers are set in the Model Explorer to indicate errors, warnings or just info. Also a `Model Validation` tab appears which shows a list of all encountered errors.

![][results]


Links
-----
[Plugin](https://github.com/openETCS/toolchain/tree/master/tool/bundles/org.openetcs.sysml.constraints)

[Directory of Constraints](https://github.com/openETCS/toolchain/tree/master/tool/bundles/org.openetcs.sysml.constraints/src/org/openetcs/sysml/constraints)

[XML of Constraints](https://github.com/openETCS/toolchain/blob/master/tool/bundles/org.openetcs.sysml.constraints/plugin.xml)

[interface]: https://raw.github.com/wiki/openetcs/toolchain/images/constraint-checker-interface.png "Constraint Checker interface"
[results]: https://raw.github.com/wiki/openetcs/toolchain/images/constraint-checker-results.png "Constraint Checker results"