Lessons learned from previous apps:

* If you're using Django, bend your data to the ORM, not the ORM to the data. Less custom code and fewer queries.
* Update the app in as few commands as possible. Even if it's one command that runs a bunch of other commands, that meta commmand serves as documentation

### Sorted CSVs
* use csvkit's csvsort to make sure csvs are in a certain order. If you know a csv is in a certain order, you can make some optimizations
  * I sort canonical interest data by reverse chronological order so when I start running into old data, I can stop. The alternative would be to maintain the time of the last run between runs (holding onto state)
  * Registration reports are sorted by lobbyist, so if a lobbyist has 20 clients, I only update the lobbyist's info the first time I see it: https://github.com/texastribune/tx_lobbying/blob/master/tx_lobbying/scrapers/registration.py
