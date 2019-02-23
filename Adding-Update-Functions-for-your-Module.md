## Learn how to register and use update functions in your MayronUI Module

It is recommended that you first read the ["Creating a new MayronUI Plugin"](https://github.com/Mayron/MayronUI-Official/wiki/Creating-a-new-MayronUI-Plugin) guide before this one.

In this guide you will learn:

* What update functions are
* How to register them
* How to use database settings
* How to control the execution of update functions

## What Are Update Functions?

Update functions are functions that map to database settings. Whenever a database setting is changed, the MayronUI engine will look up the update functions registration table to check if an update function is available for that database setting. If one exists, the module's internal `data.settings` table is updated and the function is called (in that order) with the new value (and a LinkedList of path keys as the second argument). 

## Step 1 (optional): Register default database settings for your module

It is useful to have some default settings registered with the database for your module. Default settings are not added to the saved variables table and so they are not stored in a file after logging out. When a setting in the saved variables table is set to `nil` then the default value is used instead.

To register default database settings, use the `db` reference obtained from MayronUI:

```lua
local tk, db, em, gui, obj, L = MayronUI:GetCoreComponents();

db:AddToDefaults("profile.myModule", {
	enabled = true;
	showTooltip = true;
	showBackground = true;
	showBorder = false;
	
	colors = {
		background = { 0.1, 0.1, 0.1, 0.8 };
		border = { 1, 1, 1 };
	};
});
```

## Step 2: Coming soon!

