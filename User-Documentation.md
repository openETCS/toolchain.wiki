= TODO Overview =

= Basic Tasks =

== Git Version Control ==

##  General
* Git is a distributed version control and file management system
	* everyone gets his/her own copy of the project on his own computer, that means:
	* work offline --> very fast
	* tracking all changes of multiple developers (modifications, adding, movings, deletions,...) and merging them

## Git Basics

### Git Data Flow
	* working directory
		* local directory of your git-project --> location of your source code / files
		* here you make your changes 
	* index (cache) - Staging Area
		* you can not commit your changed files until you have "staged" them (add)
		* after staging your files (taking a kind of a snapshot), you can commit
		* purpose: the staging area allows you to control what you want to commit
		* not completed modification can left out of the commit
		* after committing, the staging area will be wiped
	* local repository
		* is a git-project on your local computer
		* by using a remote repository (e.g. GitHub), the local repository shall be an exact copy (clone) of the remote-git project (in most cases of the openETCS-project)
		* changes to your local files will be saved in your local repository by committing
	* remote repository
		* is a centralized git server that hosts git-projects (GitHub)
		* is not needed for using Git, but it is an easy way to share Git-projects to different users/developers
		
### Installation
	* on windows, there are different ways to use git:
		* via command line (bash) (which is the recommended method to learn Git): http://git-scm.com/
		* or you can use graphical interfaces (GUI Clients): http://git-scm.com/download/gui/win
		* download and install your prefered method
		* while installing the program, on "Select Components" select "Simple context menu (Registry based)" --> "Git bash Here" and "Git GUI Here", that eases the handling with Git (later using the default settings is fine)
	* on Linux (e.g. Ubuntu):
		* run in command line:
		sudo apt-get install git 
		
### Setting Up a Git Repository
	* git init
		* the git init command initializes a new Git repository, this places a project under revision control
		* a (hidden) .git folder will be added, the revisions will be recorded here (contains the necessary metadata)
		git init [the current directory will be transformed into a Git repository]
		git init <directory> [a empty Git Repo will be created in the specified directory]
	* git clone
		* the git clone command creates a copy of an existing Git repository
		git clone <repo> [clone a given (also local or remote) repository onto your local machine]
		git clone <repo> <directory> [cloning the Repo in the specified directory locally]
		* there is no distinction between working copy and the central repository (unlike SVN) - they are all full-fledged git repositories
	* git config
		*git wants to know who you are, therefore run git bash, type the following lines and confirm each line by hitting enter:
			git config --global user.name "Name"
			git config --global user.email "email@example.com"
		* these information will be recorded with your commit/snapshot

### Recording Snapshots
	* git add
		* the git add command moves changes from the working directory to the staging area
		* this allows you to prepare a snapshot before committing your work
		git add <file> [stages all changes in the <file> for your next commit]
		git add <directory> [stages in the specified <directory>]
	* git commit
		* commits the staged snapshot, this command launches an editor (vim by default) for adding a commit message, after saving and closing the editor your commit will be be created
		* instead of starting an editor you can type git commit -m "<massage>"
		* the git commit -a command commits a snapshot of all changes in the working directory, but only those files that are added at some point in their history (git add)
	
* starting versioning:
	* 
	git
	* Transforms the current directory in a Git repository. This creates a git folder is created in the current directory to record revisions of the project.

==to be continued==

== TODO Modeling Blocks (SysML) ==

== Data Dictionary ==

This plugin contains the data dictionary plugin which contains data structures, variables, messages, etc. from the ETCS System Requirements Specification (SRS). The plugin registers a UML model, which contains the information from the SRS. After registration, the UML model is available as a UML library.

=== Plugins ===
The plugin consists of the following parts:
<pre>
org.openetcs.datadictionary
org.openetcs.datadictionary.feature
</pre>

=== Usage ===
To use the plugin, right click on the SysML model from the Papyrus model explorer and select <tt>Import | Import Registered Package</tt>. The select <tt>openETCSDataDictionary</tt>.

[[https://raw.github.com/wiki/openetcs/toolchain/images/data-dictionary.png]]

=== Transformation ===
There is a standalone application that generates the <tt>.uml</tt> file from the Bitwalker XML files. The tool <tt>org.openetcs.datadictionary.transform</tt> can be found in the standalone folder of this repository. To generate the <tt>.uml</tt> file just execute it as a standalone Java application. The generated <tt>.uml</tt> file is saved into the <tt>/generated</tt> folder.

=== Further Links ===
* [[Data Dictionary Plugin Development]]
* [[Data Dictionary Design Specification]]
* [[Integration-of-Data-Dictionary-into-Papyrus]] (Original Proposal)
* [https://github.com/openETCS/requirements/blob/master/D2.4/D2_4.pdf D2.4 OpenETCS Methods: Definition of the methods used to perform the formal description]
* [https://github.com/openETCS/toolchain/tree/master/tool/bundles/org.openetcs.datadictionary]
* [https://github.com/openETCS/toolchain/tree/master/tool/bundles/org.openetcs.datadictionary.feature]
* [https://github.com/openETCS/toolchain/tree/master/tool/standalone/org.openetcs.datadictionary.transform]

== Authoring Requirements (ProR) ==

Requirements are managed with [http://eclipse.org/rmf/ Eclipse RMF].  Please check out the RMF documentation for now:

* [https://wiki.eclipse.org/RMF/User_Guide/Tutorial#Create_the_Model Tutorial]
* Note that the RMF documentation is included in the built-in Help of openETCS.

== Tracing Requirements and SysML Models ==

The Tracing Features allow the linking of *ProR Requirements* and *SysML Model Elements*.  This is realized within the requirements model by using the internal links (SpecRelations) and requirements that act as proxies to the SysML Model element.  Note that both, links and proxies, can be extended with additional attributes.

Change Tracking is done by using the Change Management Plug-in described below.

This section describes how the tracing feature is configured and used.

[[https://raw.github.com/openETCS/toolchain/master/tool/documentation-artwork/icons/text.png]] Resources:
* Code available at https://github.com/openETCS/toolchain/tree/master/tool/bundles/org.openetcs.pror.tracing
* Specification available at https://github.com/openETCS/toolchain/tree/master/PositionPapers/FormalMind

=== Before Getting Started ===

We assume that you have openETCS installed, and open with a ProR requirements model and a SysML model.

[[https://raw.github.com/openETCS/toolchain/master/tool/documentation-artwork/icons/lamp.png]] We suggest switching to the Papyrus Perspective, to have all relevant Views on the screen. (<tt>Window | Show View | Other...</tt>)

=== Creating the required data types ===

A number of datatypes must be created that are being used in the tracing configuration.    Please create the following elements, or make sure that they exist.  The names are just recommendations that are used throughout this chapter:

* You need the requirements model open and focused.
* The datatype configuration dialog is opened via <tt>ProR | Datatype Configuration...</tt>.
* Datatypes for the Proxy Element:
** '''Proxy Type:''' This is a <tt>Spec Object Type</tt> for the proxy elements.
** '''Description:''' This is an <tt>Attribute Definition String</tt> that is a child of '''Proxy Type:'''.  This is where the URL to the linked element is stored.
** '''T_Proxy:''' This is the <tt>Datatype Definition String</tt> that is associated with '''Proxy Attribute:'''.
* Datatypes for the Link Element:
** '''Link Type:''' This is a <tt>Spec Relation Type</tt> that connects the '''Proxy Type:''' with the requirement.

You are free to add additional attributes to '''Proxy Type:''' and '''Link Type:''', which will simply be ignored by the Plugin.

=== Configuring Tracing Plug-In ===

* You need the requirements model open and focused.
* Select <tt>ProR | Presentation Configuration</tt>
* From the dropdown <tt>Select Action...</tt> pick <tt>Tracing</tt>
* Upon selecting the newly created configuration element, the property view shows 7 entries:
** '''Attribute Names:''' Enter the attribute name you picked earlier ('''Description''').  Note: That you need to type the name exactly as you created it earlier.
**  '''Datatype:'''  The datatype you created earlier ('''T_Proxy''').
**  '''Link From Target: '''  Whether the source of the link is the SysML Proxy, and the target the requirement, or the other way around.
**  '''Link Type: ''' The SpecRelationType you created earlier ('''Link Type''').
**  '''Package Prefix: ''' (Advanced users) This is the package namespace of the Java object that is being dragged on the requirement.  If the namespace fits the beginning of the dragged object, then the drop operation is enabled.  The default (org.eclipse.uml) fits all Papyrus model elements.  Changing this allows to configure multiple tracing integrations without interfering with each other.
**  '''Proxy Attribute:''' The attribute from the Proxy attribute, from the drop down ('''Description (String) Proxy Type''')
**  '''Proxy Type: ''' The SpecObjectType you created earlier ('''Proxy Type:''')

=== Using the Tracing Plug-In ===

Traces are established with Drag&Drop from the Papyrus '''Model Explorer''' to the ProR '''Specification Editor'''.  Thus, both must be visible.

[[https://raw.github.com/openETCS/toolchain/master/tool/documentation-artwork/icons/alert.png]]  The model explorer will be empty if the Papyrus editor is not visible.  Therefore, you must rearrange the editors so that both the ProR Requirements Editor and Papyurus Model Editor are visible at the same time.  Here is an example on how this can look like:

[[https://raw.github.com/openETCS/toolchain/master/tool/documentation-artwork/plugin-pror-tracing/window.png]]

=== Tipps, Tricks, Notes, etc. ===

* Model Changes from the Papyrus Model will propagate upon saving.
* The current implementation is not very efficient.  Should you encounter performance problems, things can be improved.  Note, however, that many performance issues are caused by Papyrus (e.g. opening a model can take several seconds).  This has nothing to do with this plugin.
* The original spec was asking for a change tracking mechanism.  This, too, will be available as part of Toolsprint 7.  In fact, this will be realized with the existing [http://formalmind.com/en/blog/integrating-requirements-and-models suspect link plugin].  Due to a pending ProR release, this is not available yet.
* Help improving the documentation by adding more information here.

== Suspect Links ==

This features allows traces to be flagged, if source or target of that link has changed.  Currently, this works for all links within requirements, as well as for links between requirements and SysML model elements (created with the [[User Documentation#Tracing_Requirements_and_SysML_Models|tracing feature]].

[[https://raw.github.com/openETCS/toolchain/master/tool/documentation-artwork/icons/flag.png]] For now, you need to explicitly install this feature, as described [[Installation#Installing_ProR_Essentials|above]].

=== Configuration ===

The feature needs to be configured only once as follows:

* You need a '''SpecRelationType''' for this feature.
* The '''SpecRelationType''' must have two boolean attributes.  We recommend calling them '''SourceChanged''' and '''TargetChanged'''.
* Don't forget to create a Boolean Datatype for the boolean flags (e.g. '''T_Changed'').
* The '''SpecRelationType''' should now look like this (here it's called '''Proxy Link Type'''):

[[https://raw.github.com/openETCS/toolchain/master/tool/documentation-artwork/plugin-pror-linkmanagement/suspect-link-configuration.png]]

* You also need to configure the '''Link Management Pesentation'''.
* Go to <tt>ProR | Presentation Configuration...</tt>
* From the <tt>Select Action...</tt> drop-down, select <tt>Linkmanagement</tt>.  This should be configured as shown below:

[[https://raw.github.com/openETCS/toolchain/master/tool/documentation-artwork/plugin-pror-linkmanagement/suspect-presentation.png]]

* The fields have the following values:
** '''Datatype''' - the datatype of the boolean flags (earlier called '''T_Changed''').
** '''Link Relation Type''' - the type we created earlier.
** '''Source Status''' - the attribute of the flag that indicates that the source changed.
** '''Target Status''' - the attribute of the flag that indicates that the target changed.
* This completes the configuration.

=== Use ===

The use is simple: 

* If the source or the target of a link changed, the corresponding flag will be set, indicated by a yellow triangle with an exclamation mark.
* The flag can also be set manually be double-clicking on the cell.
* The flag can be reset by double-clicking as well (this should happen after verifying that the trace in its current form is still valid.
* If you link to a an element that is not a requirement (e.g. a SysML model element), you need to save the model for the flag to be set.

[[https://raw.github.com/openETCS/toolchain/master/tool/documentation-artwork/icons/lamp.png]]  Tip: Typically, you see the flag only in the properties view.  But of course you can add the corresponding flags ('''SourceChanged''' and '''TargetChanged''') to your Specification View as well, giving you a quick overview of changes, if you expand the links.

== Generating Documentation ==
Eclipse toolchain plug-in generates Eclipse Help documentation (a hierarchy of HTML files) and PDF documentation from toolchain repository.

[[https://raw.github.com/openETCS/toolchain/master/tool/documentation-artwork/plugin-documentation/description.png]]

It is necessary to create a Jenkins job to generate automatically toolchain documentation. This job launches mediawiki file cloning process from Github repository to the user’s local machine. In this way, toolchain documentation is cloned. Also, Jenkins job activates documentation generation running build.xml file using Ant to generate Eclipse help, PDF documentation and a table of contents dynamically.

Eclipse help HTML files and a PDF file are generated in "org.openetcs.toolchain\OpenETCS_toolchain" folder.

The following image shows generated Toolchain Documentation openETCS Guide available selecting <tt>Help | Help Contents</tt>in the tool.

[[https://raw.github.com/openETCS/toolchain/master/tool/documentation-artwork/plugin-documentation/eclipse_help.png]]

[[https://raw.github.com/openETCS/toolchain/master/tool/documentation-artwork/icons/lamp.png]] Tip: Subpage links should include real section name. Moreover, the spaces between words should be replaced with underscore. E.g. [ [ Documentation#Tracing_Requirements_and_SysML_Models|tracing feature ] ]


=== Before Getting Started ===
We assume that you have openETCS Toolchain and Jenkins installed.


=== Jenkins job configuration ===
* Jenkins job creation

The first step is to create a new free-style Jenkins job named "openETCS_toolchain_job". This job will launch cloning process and documentation generation daily. 

[[https://raw.github.com/openETCS/toolchain/master/tool/documentation-artwork/plugin-documentation/job_creation.png]]

* Jenkins job configuration
In Source Code Management section, select Git and introduce de OpenETCS toolchain wiki URL as is shown in the following image. Also, it is necessary to select Check out to a subdirectory as Additional Behaviours option to specify the local destination folder within the plug-in folder (org.openetcs.toolchain\cloned_repository). Finally, select Clean after checkout as Additional Behaviours option.

The following image shows Source Code Management section configuration. In this case, it has to be taken into account that openETCS Eclipse tool is placed in C:\ and the toolchain plug-in is located in “plugins” folder.

[[https://raw.github.com/openETCS/toolchain/master/tool/documentation-artwork/plugin-documentation/source_code_management.png]]

In order to automate the job execution, introduce @daily in the Build Triggers section to specify that the job will be executed daily. Anyway, the user could launch the job execution whenever he/she wants.

[[https://raw.github.com/openETCS/toolchain/master/tool/documentation-artwork/plugin-documentation/job_schedule.png]]

In the Build section, select Invoke Ant as Add build step option to allow Jenkins to locate and execute build.xml file using Ant. The path to the file should be specified using Build File textbox. From the previous example, the following path is needed:

C:\openETCS-win32_32\plugins\org.openetcs.toolchain

[[https://raw.github.com/openETCS/toolchain/master/tool/documentation-artwork/plugin-documentation/path.png]]

Finally, push Save button to save the job and its settings.