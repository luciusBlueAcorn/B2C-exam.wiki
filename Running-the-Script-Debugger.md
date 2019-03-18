## Docs
[script debugger docs](https://documentation.b2c.commercecloud.salesforce.com/DOC2/topic/com.demandware.dochelp/SiteDevelopment/RunningtheScriptDebugger.html)

## How To

**Do not do this on production**

**NOTE** Cartridge must be in both the Business Manager site and the cartridge path of the site

1. Switch to the Debug perspective. Window > Open Perspective > Other > Debug
2. click the arrow next to the bug icon
3. from the menu, select your [configuration](https://github.com/luciusBlueAcorn/B2C-exam/wiki/Configuring-a-Script-Debugging-Session) you created
4. Add breakpoint to your code by clicking in the margin to the left of your code.
5. Open storefront in ta browser and perform the action that triggers the script.The debugger launches and stops at the first breakpoint. At this point you can step through your script.

## Stepping thru the script

[Stepping Through a Script Docs](https://documentation.b2c.commercecloud.salesforce.com/DOC2/topic/com.demandware.dochelp/SiteDevelopment/SteppingThroughaScript.html)

Once the script hits a breakpoint, action is suspended. To resume the halted script, click the **Resume** button or use one of the stepping commands to continue the script execution

Stepping commands are:
* Step into
* Step Over
* Step Return