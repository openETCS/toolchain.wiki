The basic release process of the OpenETCS tool chain proceeds as follow:
* 1. Create a milestone after every Sprint (every two weeks) : Every sprint terminates with a _Milestone releases_
* 2. Select a date for the next _Release_
* 3. Decide on the next release contents with the users: The next milestone releases will be then _Release candidates_

The releases can be found here : https://github.com/openETCS/toolchain/releases

The intermediate build (that are not released) may be found here  https://openetcs.ci.cloudbees.com/job/openETCS-tycho/
## Milestone releases process
A milestone will 
* Correct bug reported in the issue tracker (tag: "bug report")
* Implement new functionalities from the issue tracker (tag: "Feature request")

A list of all the steps are given here: [Checklist](https://github.com/openETCS/ecosystem/wiki/Release-Checklist)

At the end of each milestone releases, WP participants should at least try to open and/or update the new milestone releases.

###  Sprint
A milestone release is realized within a _Sprint_ as follows
 * At the beginning of each sprint participants will set their engagement for the sprint [Sprint Activity Log](https://github.com/openETCS/toolchain/wiki/Toolchain-development#sprint-activity-log)
 * The tasks assigned to the milestone will be retrieved from the Backlog and from  the previous sprint according to the participants and the effort they can invest in the current sprint.
 * The last scrum session of the sprint will report the unfinished tasks to the backlog

![sprint timeline description](https://github.com/openETCS/toolchain/blob/master/T7.3/images/sprint-timeline.jpg)
![](https://github.com/openETCS/toolchain/blob/master/T7.3/images/sprint-timeline.jpg)
## Release 
A set of test for each feature (plug-ins and tools) should be provided.

* Select a Release date
* Decide the minimum contents
* Create release candidates (see the checklist for milestone release) 
* Add RC qualifier
* Test all features (plugin and tools)
* Report Bugs
* Fix bug

The release process will be enrich with experiences the process