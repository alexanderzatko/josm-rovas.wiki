JOSM-Rovas is a plugin for [JOSM](https://josm.openstreetmap.de/), that allows user to automatically create a work report in [Rovas](https://rovas.merit.world/) when uploading a changeset into OSM database.

**Current situation**

Currently, user willing to create a Rovas work report for the time spent editing in the JOSM editor must perform the following steps:

1. record (using another app, stopwatch...), or estimate the total time he/she spent working on in the app,
2. log into Rovas,
3. Locate the OSM project,
4. create a new work report using the labor time value from #1.

The goal is to make taking those actions unnecessary by developing a JOSM plugin (and a corresponding Rovas functionality).

**New situation**

_One-time setup:_
1. user selects and installs a plugin from the list of plugins in JOSM
2. restart JOSM
3. in the preferences for the plugin the user specifies:
a. Rovas username and password
b. the project in which the report should be created - default value will be provided
c. ID of the Rovas (NACE) category for the work report - default value will be provided
d. description - default (English) value will be provided.

_Steps to undertake when saving changeset:_
version 1: check the "create work report in Rovas" checkbox
![](http://37.205.11.79/var/www/html/saveDialog_v1.png)
version 2: click the Rovas tab and check the "create work report in Rovas" checkbox
![](/var/www/html/saveDialog_v2.png)