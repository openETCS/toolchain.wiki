# Process

* Product Backlog Items are called **Features**, which are managed as **labels** in the governance issue tracker.
* A Feature is broken down into **Feature Parts**.  A Feature Part is represented as an issue in the governance tracker.  A Feature Part is assigned to exactly one WP.
* A feature part has an estimate in the form of SP.
* A WP has a label corresponding to each feature part.  This allows the WP to brake down a feature part further into issues.
* Each WP has a wiki page describing the interface to product backlog.


Based on discussions with Marc and Bernd, and suggestions from David:

* Product Backlog items are typically user stories. Template: "As a {ROLE}, I want {GOAL}, [so that {BENEFIT}]"
* Backog Items have short labels, for which we have corresponding Tags in the Issue tracker.
* A Backlog item will be realized from Tasks, which are the issues in the issue tracker.
* Tasks are estimated in Story Points, which are recorded at the end of the title like this: "(SP:3)"
* A Story Point corresponds to one Person-Day
* Tasks should be designed so that one person can resolve them, and it should be clear what it means for a Task to be "done".  
* Tasks should have a tag describing the skills required for solving them.

With this, we can automatically generate the following reports:

* List of unassigned Tasks, ordered by Skill
* Weekly performance of contributors in Story Points (we may want to keep a lookup table, so that we can track performance of an organization, rather than individuals)
* Up to date status of what everybody is working on

Further useful reports would be:
* Progress on Product Backlog Items (e.g. in % completed)
* Matching of progress against the Sprint-Tags
