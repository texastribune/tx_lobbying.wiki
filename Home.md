Lessons learned from previous apps:

* If you're using Django, bend your data to the ORM, not the ORM to the data. Less custom code and fewer queries.
* Update the app in as few commands as possible. Even if it's one command that runs a bunch of other commands, that meta commmand serves as documentation