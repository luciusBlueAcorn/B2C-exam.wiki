## Prompts

Configure and use the debugger to inspect script and pipeline functions

## Docs
[debugging pipelines docs](https://documentation.b2c.commercecloud.salesforce.com/DOC2/topic/com.demandware.dochelp/SiteDevelopment/Debugging.html?resultof=%22%70%69%70%65%6c%69%6e%65%73%22%20%22%70%69%70%65%6c%69%6e%22%20)

## How to

Track the execution of a pipeline step by step in UX Studio. Operates on a graphical representation of the pipeline.

1. Select a site and click Storefront
2. Open UX Studio
3. click the lil bug icon and select Debug configurations
4. In the Configurations window, double click **Salesforce B2C Commerce: Pipeline Debugger**
5. Enter the debug session name
6. Enter the Site to Debug
7. Click Debug
8. Navigate to the pipeline you want to debug. (example: Cart.xml)
9. Right click the node in the pipeline where you want to start debugging ( example Cart-PrepareView)
10. Select **Add/Remove Pipeline Node Breakpoint** (or use icon in the toolbar)
11. return to the storefront
12. navigate to the location you want to investigate. Keep going until the debugger returns to studio, triggering the breakpoint.
13. Studio prompts with a confirm perspective switch dialog
14. click yes
15. debugging perspective opens
16. use the step buttons to step thru the pipeline to identify problem causes

