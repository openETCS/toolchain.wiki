This page is the starting point regarding the SysML to Classical B transformation.

Work Plan
---------
* Move the existing transformation from https://github.com/astante/openetcs-sysml-to-b to https://github.com/openETCS/toolchain (Alexander Stante)
* Finish the redesign of the transformation. New design uses a intermediate Classical B ecore model, which will be used for a model 2 text transformation (Alexander Stante)
* Complete constraints on the SysML level that are necessary to create a Classical B model. The existing plugin https://github.com/openETCS/toolchain/wiki/SysML-Constraint-Checker-Plugin should be used for further extension. (Alexander Stante)

Ideas
-----
* Use value ranges of the data dictionary and formulate constraints based on them for Classical B.
* Formulate constraints at SysML level that will be translated to Classical B. One idea could be to formulate the constaints with OCL.

General Issues
--------------
* One way transformation from SysML to Classical B makes it hard to fix errors on SysML level which are encountered during work on Classical B