If you are using [GMLive](https://yellowafterlife.itch.io/gamemaker-live), you can have resources with live reload be easier to spot via "Show GMLive badges" setting.

![image](https://user-images.githubusercontent.com/731492/36642348-f18d769c-1a46-11e8-855b-a9d686d904da.png)

Options are as following:

* "Hide" will not show badges at all.
* "Show on items" will display badges on assets themselves, but not on containing directories.
* "Show everywhere" will display badges on assets and their containing directories.
    <br>(so that a directory has a badge if at least one item inside uses live reload)

The setting (and the according checks) only takes effect if the project has an extension named "GMLive" with a script named "live_init" inside; badges are shown based on presence of [live call](http://yal.cc/r/17/gmlive/#api-live) functions in each according file.