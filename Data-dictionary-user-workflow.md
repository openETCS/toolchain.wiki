This page proposes a user workflows for data dictionary. The accepted proposition is [Using imported user packages](https://github.com/openETCS/toolchain/wiki/Data-dictionary-user-workflow#accepted-using-imported-user-packages).

# (Rejected) Using registered packages for data dictionary

## Pros: 

Each time the plugin is built, a transformation in produced to update other models.


## Issues: 

* Each time someone modifies the data dictionary, a plugin has to be build and the workspace updated.

* The data dictionary should not be part of the toolchain because it is workspace specific.

* Users want fast feedback for their changes.


## Proposed solution: 

_Using a local eclipse update site that can be stored within the user project._

This update site is part of the user git repository. It allows for local updates of user workspace and reviews of changes without pushing the git repository. A user can also pull the git repository and update his workspace using this local update site.

## The user workflow

![data dictionary user workflow](https://raw.githubusercontent.com/wiki/openetcs/toolchain/images/registered_package_datadictionary_user_workflow.png)

## Automatisable steps:

* Updating the data dictionary plugin.

* Pushing the local update site.

* Updating workspace (load the new plugin).


## Issues

* Conflicts may arise, they are similar to conflicts with other models.

* The git repository may bloat up because we store binaries.


# (Accepted) Using imported user packages

Using imported packages is simpler. The only constraint here is to save all models before modifying an imported package, otherwise modifications will not be propagated.

## The workflow

The workflow is based on EMF compare tool, is easy to follow, but conflicts can arise (concurrent modifications on same objects). For conflict resolution we propose EMF Compare tool which allows for comparing and merging EMF models.

The workflow is an usual process using git. First users pull the remote to have a version of the workspace that is up to date. Then they make their changes, commit the changes to their local repository and fetch upstream to get changes (if any) from the remote repository. Then there are two possibilities, there are no conflicts so the user can push his changes, otherwise he has to resolve conflicts first.

![data dictionary user workflow](https://raw.githubusercontent.com/wiki/openetcs/toolchain/images/user_model_datadictionary_workflow.png)

If there are conflicts a dialog box pops up and asks what to do, the way to precise is depicted in the picture below.

![conflict resolution](https://raw.githubusercontent.com/wiki/openetcs/toolchain/images/user_model_datadictionary_conflicts.png)






