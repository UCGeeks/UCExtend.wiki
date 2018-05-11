### UC Extend – Extending the Microsoft UC Experience
UC Extend expands on the capabilities of the Lync and Skype for Business clients, and best of all its free and open source! UC Extend’s vision is to build in functionality to extend the features of the Microsoft UC client, improve user adoption by delivering managed learning, improve customer satisfaction and make administration of non-domain joined machines easier. If you are interested in contributing to the project please get in touch, we'd love to have you!!

## Feature Summary
* Presence Switcher – Change your Lync or Skype for Business presence based on time of day, day of week and for a fixed time and computer idle period
* Registry Monitor – Monitor and enforce registry key values
* Customer Support – Give your customers quick access to support and training information
* UC Client Custom Menus – Create custom menus that are accessible directly from Lync or Skype for Business

## Installation and Release Notes
v1.5.25 - latest published
[Download is here](https://gallery.technet.microsoft.com/UC-Extend-Extending-the-UC-4ac8f42c)

## Presence Switcher
The first 5 time of day options are processed from the top down, with the last enabled and active time period being of higher precedence i.e if 2 time periods overlap and are both enabled, the one lower down the list take precedence. The application will only attempt to set presence once per day, sign-in, or when settings are updated. We figured it would annoy people if the application where to override user-initiated presence change, however we am considering a “force presence” option.

"Set Me As" options are processed in addition to the above mentioned settings and will always override the time of day settings for the period they are active. Currently both of these options revert presence back to “Available” when the conditions are no longer met and nothing else is active, however the plan is to cache the previous state.

Ignore the Unanswered Calls stuff for now, but you get where that might go 🙂
image::http://ucgeek.net/wp-content/uploads/2015/05/120.png[UCExtend Settings]

## Registry Monitor
Registry Monitor monitors a specified registry item, and when it changes enforces a set value.

## Customer Support
The Customer Support function allows you to add quick launch items to the task tray launcher, and provides a “Contact Support” pop up so your customers can easily get in touch.

## Quick launch:
image::http://ucgeek.net/wp-content/uploads/2015/05/LyncSupportTool_Menu1.png[UCExtend Quick Launch]

## Support Contact popup:
image::http://ucgeek.net/wp-content/uploads/2015/05/LyncSupportTool_LyncMenu31-1024x780.png[UCExtend Support Contact Popup]

## UC Client Custom Menus
Easily add custom menu items to the Lync or Skype for Business client. Custom menu items can launch web pages or applications. The default application settings add a menu to open the Presence Switcher settings:
image::http://ucgeek.net/wp-content/uploads/2015/05/217.png[UCExtend Custom Menus]

## UC Client Installer
During installation you have the option to install the standalone Lync client using the Office Customization Tool. Here are the requirements:
The Lync 2013 installation files are located in the same directory as the installer in a folder named “Install_Lync2013Client”. Using the Office Customization Tool, create a setup customization .msp file named OCT_Lync2013Client.msp, and locate it in the same directory as the installer.

## Using UC Extend
On first run if the settings.xml file does not already exist, it will be automatically created. Currently only the Presense Switcher settings are avaliable from the application settings, all other settings need to be managed from the settings.xml file. Program images and icons can also be customised by overwriting the defaults with ones of the same size and type. Images are located in the program images directory.

XML Settings File%LOCALAPPDATA%Andrew MorpethCustomer Support ToolSettings.xml
image::http://ucgeek.net/wp-content/uploads/2015/05/LyncSupportTool_Xml1-1024x501.png[UCExtend Settings File]

Settings Menu## 
Some settings can also be accessed from application settings by right clicking the task tray icon and selecting “Settings”:
image::http://ucgeek.net/wp-content/uploads/2015/05/1110.png[UCExtend Settings Menu]

## Logs
Logging is currently VERY limited but you may find something helpful to troubleshoot issues if luck is on your side 🙂
%LOCALAPPDATA%\Andrew Morpeth\Customer Support Tool\Logs

## Requirements
* Lync 2013 or Skype for Business client (untested on Lync 2010)
* Tested on Windows 8, 8.1 (more to come)
* .Net Framework 4.5
* Creating custom menu items in Lync requires permissions to the LocalMachine registry hive
* Registry watchers may require permission to the registry, denpending on the registry keys you are watching
* Run at Windows start up currently requires that the app runs as admin, this is problematic in newer versions of Windows that are more secure. I am close to releasing a version that stores application settings in the users AppData folder to alleviate the problem, and allow it to start. This initial fix will not help where Lync custom menus or registry watchers that access the LocalMachine registry hive are in use, but will hopefully be resolved in a later release

## Known Issues
## Set Me As options revert presence to “Available” when conditions are no longer met, this will be resolved in a later build
## Settings and input data validation requires further work
## Feature Requests
## Multi-language support
## Centralised management of application config
## Managed content delivery, initially for the purpose of training
## Presence override mode
## Build out separate app which only includes presence switching function?
## Add custom presence states to drop down list
## Improve logging
## Separate user and application settings
## Option to set DND during phone call


