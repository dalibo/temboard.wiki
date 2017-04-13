In this page anyone can add notes about the Temboard User Interface specifically on things that can be improved.

## Page Headers

![capture du 2017-03-07 14-10-35](https://cloud.githubusercontent.com/assets/319774/23657743/f7fcfa3a-033f-11e7-8772-e873bdcf33f6.png)

It looks like page headers are clickable. They are not. We should use a color different than blue.

## Login

Users can get confused by the different login forms. It's difficult to know which username/password to provide.
It would be better to make it more clear to what we are trying to login (ie. temboard application or instance).

Edit: It's better now but could be even better by explaining a bit more what the login is for/
Thomas R. suggest to add something like "Please login to the PostgreSQL agent/instance".

## Home page

The temboard home page listing the different instances could be cleaned up. A simple list of instance could be used. Maybe not a table but cards.
Then each instance could have it's own home page.

### Empty list

If the list of instances is empty, tell it and explain why.

## ~~Menu~~

~~Difference between per instance functionalities and temboard general actions could be made more obvious.
"login", "manage" should not be displayed in the same menu as "dashboard", "supervision", etc...~~

## ~~Arrow/expand arrows~~

~~It's usually more natural to have an arrow pointing to the right when a panel is collapsed. Currently, it points to the left.~~

![capture du 2017-03-07 13-59-34](https://cloud.githubusercontent.com/assets/319774/23657748/fba0218a-033f-11e7-8df4-91a84b4502c5.png)

## ~~Settings~~

~~It may be a bit confused what is temboard ui management and DB Settings.~~

~~I would be in favor of using~~
 - ~~"Settings" for the UI (users, groups, instances, etc...) with a simple cog icon~~
![capture du 2017-03-10 14-57-55](https://cloud.githubusercontent.com/assets/319774/23797836/103d53e2-05a2-11e7-9d7c-e92d1e27cb97.png)
 - ~~"(DB) Configuration" for the database configuration files (pg_hba.conf, postgres.conf) with a multi-cog icon.~~
![capture du 2017-03-10 14-58-14](https://cloud.githubusercontent.com/assets/319774/23797837/105a94fc-05a2-11e7-8c54-92a29fc7f4a6.png)

### Instance created with no group

Prevent the user from creating an instance without a group. If the administrator creates an instance with no group, he may not see it in the list of instances on home page.

## Full screen

For some monitoring pages, it may be useful to display them with no menu, navbars and full screen.

## Configuration

### Button to reset setting

The undo icon should be changed.

### Save and reload button

Duplicate "save and reload button" and put one on top.

### Alerts are closable

Alerts to invite user to restart instance should not be closable.

## Activity plugin

### ~~pause/resume~~

![capture du 2017-03-17 14-45-13](https://cloud.githubusercontent.com/assets/319774/24045743/64c8b57c-0b20-11e7-81b7-b715bc3ac817.png)

~~Pause/resume should be only one button.~~

### ~~Terminate backend~~

~~Make it so the "terminate backend" button appears only appropriate.~~

### Pause

Make it more obvious that activity needs to be paused in order to be able to terminate backends.

Refresh duration could be displayed.

### Reword "Running"

The word running may not be accurate. Actually it shows the list of all the current backends (including blocking or waiting ones).

### Show badges with count of waiting or blocking backends

![capture du 2017-04-03 14-18-09](https://cloud.githubusercontent.com/assets/319774/24608825/7c0375b4-1878-11e7-85a5-b06a1e390151.png)

This would require an addition on the API to ask the agent for a count instead of a complete request.

### Filters / Sorting

Users should be able to filter the list. By database or user for example.

Sorting by duration could also be useful.

## Supervision plugin: duration choice

Here's a good example duration choice (period).

![capture du 2017-03-21 13-44-17](https://cloud.githubusercontent.com/assets/319774/24147917/bdb0fe0a-0e3c-11e7-8f8c-bf695984d114.png)

## Supervision plugin: grouping charts by type of metric

Some charts are related to system metric only (loadavg, cpu, memory etc..) and others are related to PostgreSQL stuffs. It would be nice to identify (visually) each type and grouping charts for each type.

## ~~Dashboard plugin: More responsive~~

~~Currently the panels in the dashboard page have a fixed width. We could probably make them more responsive.~~

## Dashboard and Monitoring: Customizable

It would be nice if users could customize the dashboard and monitoring pages.
This means that they could for example:
 - add/remove some charts,
 - move them around.
Result of customization should be saved (in local storage for example).