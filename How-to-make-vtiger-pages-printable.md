This css file will make the vtiger system more print friendly.

# Usage
edit the file 

**layouts/vlayout/modules/Vtiger/Header.tpl**

add the line 

`<link rel="stylesheet" href="/print.css" type="text/css" media="print" />`

in the head section  beneath the line:

`<link rel="stylesheet" href="libraries/jquery/chosen/chosen.css" type="text/css" media="screen" />`

copy the file print.css from the repository and locate it somewhere on your html directory ( possibly in the root dir as suggested on example above)

I have not tested this on any system but my own so please use at your own risk!
what more I have not tested this file with version upgrades or updates.