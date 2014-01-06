**Note:** you can reopen this page any time via Help | Welcome.

### Open Extended Tool Construction Set (openETCS)

This tool-chain targets the modelling and development of on-board unit for ETCS ([European Train Control System](https://en.wikipedia.org/wiki/European_Train_Control_System)).

Thank you for using openETCS.  Here are a few pointers to get you started:

- [Project Homepage](http://openetcs.org)
- [Issue Tracker](https://github.com/openETCS/toolchain/issues) for reporting bugs and feature requests.
- Support Forum: Currently, we have neither a forum nor a support mailing list (only developer mailing list).  Please use the issue tracker for the time being for getting help.

### First Steps

- Connect to the modeling repository
- A first tutorial on the tool-chain is available at: FIXME
- Complete User documentation is available at: FIXME

### Connecting the Model Repository

This assumes that you installed openETCS and opened it.

You have two options here: You can (1) use an existing clone of the model repository, if you cloned it before.  Or you can (2) tell Eclipse to clone the repository for you.

#### (1) use an existing clone of the model repository

- File | Import ...
- Git | Projects from Git
- Existing local repository
- Add...
- Browse to the local copy of the modeling repository and hit Finish
- Click Next (Import existing projects)
- Click Next again: Deselect all except "model"
- Click finish: You are done.

#### (2) tell Eclipse to clone the repository for you

- File | Import ...
- Git | Projects from Git
- Clone URI
- Provide this URI: git@github.com:openETCS/modeling.git
- Click Next: You can clone all branches (recommended) or just "master"
- Click Next
- Click Next again (Import existing projects)
- Click Next again: Deselect all except "model"
- Click finish: You are done.

#### Next step

No matter whether you followed (1) or (2), there should be one Project in the workspace (called "model") with the subfolders sysml and subset26.

### Read-only or writable?

If you configured SSH and are a committer to the project, then you will be able to push data back to the server.  Files will always be writable, no matter whether you have push privileges or not.
