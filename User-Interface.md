In this page anyone can add notes about the Temboard User Interface specifically on things that can be improved.

## Login

Users can get confused by the different login forms. It's difficult to know which username/password to provide.
It would be better to make it more clear to what we are trying to login (ie. temboard application or instance).

Edit: It's better now but could be even better by explaining a bit more what the login is for/
Thomas R. suggest to add something like "Please login to the PostgreSQL agent/instance".

## Full screen

For some monitoring pages, it may be useful to display them with no menu, navbars and full screen.

## Configuration

### Save and reload button

Duplicate "save and reload button" and put one on top.

## Activity plugin

### Reword "Running"

The word running may not be accurate. Actually it shows the list of all the current backends (including blocking or waiting ones).

### Show badges with count of waiting or blocking backends

![capture du 2017-04-03 14-18-09](https://cloud.githubusercontent.com/assets/319774/24608825/7c0375b4-1878-11e7-85a5-b06a1e390151.png)

This would require an addition on the API to ask the agent for a count instead of a complete request.

## Monitoring: Customizable

Result of customization should be saved (in local storage for example).

## Settings

## Status

Tell the user how long ago was the last check (30 sec ago).

## Charts

Highlight areas for unavailable postgres instance.