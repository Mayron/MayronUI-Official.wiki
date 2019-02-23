## Learn how to create a new MayronUI Plugin

In this guide, you will learn how to create a new MayronUI plugin, such as `MUI_TimerBars`. MayronUI plugins are AddOns that have a dependency on `MUI_Core` and are registered as modules with the engine. Once a module is registered, you receive a module class that inherits special functions which are automatically called during MayronUI AddOn events.

## Step 1: Create the AddOn files for your plugin

Your `.toc` (table of contents) file should look something like this:

```toc
## Interface: 80100
## Title: |cff00ccffMUI|r <My Plugin>
## Dependencies: MUI_Core

<My Plugin>.lua
<My Plugin>.config.lua
```

Replace `<My Plugin>` with the name of your AddOn/plugin. `<My Plugin>.config.lua` will contain all of your config files that get injected into the `MUI_Config` AddOn when rendering the plugin's config menu. This is optional since you may choose to not use the config system (although it is a recommended next step).

Then create the `<My Plugin>.lua` file and place them in a folder named `MUI_<My Plugin>`. It is important that the `.toc` file has the exact same name as the folder name, else it will not be loaded! Add the folder into your `interface` folder.

## Step 2: Create the module:

To ensure that your plugin loads once the MayronUI engine has started (including the database), you need to create and register a module for your plugin. Inside `<My Plugin>.lua`, add the following template code:

```lua
-- returns the Toolkit, database, event manager, GUI Builder, Objects library, Locales
local tk, db, em, gui, obj, L = MayronUI:GetCoreComponents();

-- "MyModuleKey" is the registration key (needed for importing)
--"My Module Name" is the human friendly module name which is shown on the config menu
local C_MyModuleClass = MayronUI:RegisterModule("MyModuleKey", "My Module Name");

-- only executed once
function C_MyModuleClass:OnInitialize()

end

-- Executed after OnInitialize but before OnEnable (only executed once)
function C_MyModuleClass:OnInitialized()

end

-- executed each time the module is enabled using module:SetEnabled(true)
function C_MyModuleClass:OnEnable()

end

-- executed each time the module is disabled using module:SetEnabled(false)
function C_MyModuleClass:OnDisable()

end
```

The only one of these that is required is `OnInitialize`. The other module event functions can be removed if not needed.

The standard convention followed in MayronUI is to append class objects with `C_`. Registering a module returns a class that inherits `BaseClass`. This class provides your module class with a bunch of additional functions:

```lua
Initialize(...)
GetModuleName()
GetModuleKey()
SetEnabled(enabled, ...)
IsInitialized()
IsInitializedOnDemand()
IsEnabled()
Hook(eventName, func)
RegisterUpdateFunctions(observer, updateFunctions, options)
ExecuteAllUpdateFunctions() -- do not manually call this
```

If you do not want your `OnInitialize` method to automatically be called, you can pass in `true` as the third argument when registering your module:

```lua
local C_MyModuleClass = MayronUI:RegisterModule("MyModuleKey", "My Module Name", true);
```

Then `IsInitializedOnDemand()` will return true and it is up to the user to manually call `Initialize()` when their module is ready to be used. This will trigger the `OnInitialize` function.

## Step 3 (optional): Importing other Modules

You should not try to call your class functions directly. Instead you usually create an instance of the class first, but in the case on modules you import them (because MayronUI has already created an instance inside the `MUI_Core.lua` code):

```lua
local myModule = MayronUI:ImportModule("MyModuleKey");
```

Then you can call class functions:

```lua
print(myModule:IsEnabled());
```
You can also import other MayronUI modules:

```lua
local timerBarsModule = MayronUI:ImportModule("TimerBarsModule");
```

## Step 4 (optional): Hooking your module onto another module:

One good use for not letting MayronUI initialize your modules (and initializing it yourself on demand) is if your module depends on another:

```lua
local C_MyModuleClass = MayronUI:RegisterModule("MyModuleKey", "My Module Name", true);
local timerBarsModule = MayronUI:ImportModule("TimerBarsModule");

timerBarsModule:Hook("OnInitialize", function(self)
	-- do stuff...
	local myModule = MayronUI:ImportModule("MyModuleKey");
	myModule:Initialize();
end);

function C_MyModuleClass:OnInitialize()
	print("My Module is initialized!");
end
```

Note that you must get the instance of the module class first to be able to call the `Initialize()` function.

MayronUI also has a helper function in case you do not need to import the other dependent module (in this case "TimerBarsModule"):

```lua
local C_MyModuleClass = MayronUI:RegisterModule("MyModuleKey", "My Module Name", true);

MayronUI:Hook("TimerBarsModule", "OnInitialize", function(self)
	-- do stuff...
	local myModule = MayronUI:ImportModule("MyModuleKey");
	myModule:Initialize();
end);

function C_MyModuleClass:OnInitialize()
	print("My Module is initialized!");
end
```

## Step 5: Creating custom module functions:

The `self` referential keyword always points to the instance of the module so you can call other class module functions inside a current function using `self`:

```lua
function C_MyModuleClass:OnInitialize()
	self:SetEnabled(true);
end
	
function C_MyModuleClass:OnEnable()
	print("My Module is enabled!");
	self:CustomFunction();
end
	
function C_MyModuleClass:CustomFunction()
	print("My function was called!");
end
```

For all class functions, a special `data` table is automatically passed in as the first parameter. You can use this to store private instance data to be passed around each function call and is not accessible to any code outside of the function (unless you leak the data by creating an external reference to it). You do not need to call a function with this value in mind, so simply pretend that it does not exist when calling it but make sure that the first parameter is `data` or a dummy parameter `_` if you do not need to use it:

```lua
function C_MyModuleClass:OnEnable(data)
	data.privateValue = "secret";
	self:SetColor(1, 2, 3);
end
	
function C_MyModuleClass:SetColor(data, r, g, b)
	print(r, g, b); -- prints "1 2 3"
	print(data.privateValue); -- prints "secret"
end
```

## Whats' Next?

* Learn how to use the Objects framework (guide coming soon!)
* Learn how to use the MayronUI Config framework (guide coming soon!)
* Learn how to register update functions for your module (guide coming soon!)