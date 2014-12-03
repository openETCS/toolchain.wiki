*this page explains how to add the Data Dictionary model generated from Bitwalker XML*

# Retrieve the generated Papyrus project

Get the [Data Dictionary project archive (DataDictonary.zip)](https://raw.github.com/wiki/openetcs/toolchain/data/DataDictionary.zip) and unpack it.

# Add the project to your workspace

In your modeling project, right click in `project explorer` and select `import`.

![import the project](https://raw.githubusercontent.com/wiki/openetcs/toolchain/images/data-dictionary-generated-model-import/step1.png)

Select `General/Existing Projects into Workspace`, click `Next`.

![import the project](https://raw.githubusercontent.com/wiki/openetcs/toolchain/images/data-dictionary-generated-model-import/step2.png)

Provide the path to the directory unpacked from the archive.

![import the project](https://raw.githubusercontent.com/wiki/openetcs/toolchain/images/data-dictionary-generated-model-import/step3.png)

Select the project to import, and click `Finish`.

![import the project](https://raw.githubusercontent.com/wiki/openetcs/toolchain/images/data-dictionary-generated-model-import/step4.png)

The project should appear in your workspace.

![import the project](https://raw.githubusercontent.com/wiki/openetcs/toolchain/images/data-dictionary-generated-model-import/step5.png)

# Importing the Data Dictionary Model

Now we have to import the model. To do so, open the modeling project `DataDictionary`

![import the project](https://raw.githubusercontent.com/wiki/openetcs/toolchain/images/data-dictionary-generated-model-import/step6.png)

Right click on the `DataDictionaryModel` in `Model Explorer`, select `Import/Import Package From User Model`. If you do not see the `Model Explorer` active `Papyrus Perspective`.

![import the project](https://raw.githubusercontent.com/wiki/openetcs/toolchain/images/data-dictionary-generated-model-import/step7.png)

Add the `DataDictionary` model to import, then click `OK`.

![import the project](https://raw.githubusercontent.com/wiki/openetcs/toolchain/images/data-dictionary-generated-model-import/step8.png)

Import all the elements by clicking `Import All` then `OK`.

![import the project](https://raw.githubusercontent.com/wiki/openetcs/toolchain/images/data-dictionary-generated-model-import/step9.png)

The new `Data Dictionary` will appear in `Model Explorer`.

![import the project](https://raw.githubusercontent.com/wiki/openetcs/toolchain/images/data-dictionary-generated-model-import/step10.png)

# Adding the project to the Git Repository

To add a project to the Git Repository right click on the project then select `Team/Share Project...`.

![import the project](https://raw.githubusercontent.com/wiki/openetcs/toolchain/images/data-dictionary-generated-model-import/step11.png)

Select the current repository (here modeling) and provide a path within repository (here generated/), click `Finish`.

![import the project](https://raw.githubusercontent.com/wiki/openetcs/toolchain/images/data-dictionary-generated-model-import/step12.png)

# What next ?

Because we use a new generated project, all references to blocks in the old one should be replaced by blocks in the new version. This may involve several hand made rewiring between models, so replacing the generated model should only occur rarely. This work done remove the old data dictionary reference from the Model.












