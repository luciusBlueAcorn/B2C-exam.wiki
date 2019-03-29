## ABOUT

The following are rough questions / topics that came up during the exam

## QUESTIONS / TOPICS

* config needed to create a server connection
  * hostname, business manager user name + password

* [server connection issue](https://github.com/luciusBlueAcorn/B2C-exam/wiki/File-Sync-Issues)
  * make sure active server and auto upload are on

* lazy loading
  * `require()`

* what happens when the log file reaches its data cap?
  * Logging will be suspended until the next day (00:00) once the 10 MB limit has been reached
  * [understanding log files](https://documentation.b2c.commercecloud.salesforce.com/DOC2/topic/com.demandware.dochelp/SiteDevelopment/UnderstandingLogFiles.html?resultof=%22%6c%6f%67%67%69%6e%67%22%20%22%6c%6f%67%22%20)

* What to do when an external service times out?
  * BM set up / code set up to listen for error event

* content slot configuration in business manager
  * what content types can be used for particular scenarios
  * for example: what ways can you display top products... Recommendations, Products
    * [configuring for recommendations](https://documentation.b2c.commercecloud.salesforce.com/DOC2/index.jsp?topic=%2Fcom.demandware.dochelp%2FRecommendations%2FConfiguringSlotsForPredictiveRecommendations.html)

* [cartridge path](https://github.com/luciusBlueAcorn/B2C-exam/wiki/Cartridges)

* creating / accessing [custom attributes](https://documentation.b2c.commercecloud.salesforce.com/DOC2/index.jsp?topic=%2Fcom.demandware.dochelp%2FCustomObjects%2FSystemobjectscustomattributetutorial.html)
  * available via `pdict.product.custom.attribute`

* Checking cache settings
  * hover with [cache profiler tool](https://documentation.b2c.commercecloud.salesforce.com/DOC2/topic/com.demandware.dochelp/StorefrontToolkit/Usingthecacheinformationtool.html?resultof=%22%63%61%63%68%65%22%20%22%63%61%63%68%22%20)
  * Use the Site > Analytics > Technical Reports to view the Pipeline Performance

* Using system object attributes
  * when to use built in or create your own

* When to use session scope

* A cartridge is not executing on the sandbox - what 2 things should you check?
  * answers include: making sure the server creds are right, making sure the target version is correct, making sure the cartridge is the correct version...
  * **RESEARCH** 

* Use of [guard](https://github.com/luciusBlueAcorn/B2C-exam/wiki/Javascript-Controllers#about-guard)
  * ex. how to guard a post over https?

* Link in content asset to product page
  * $url()$ - creates an absolute url that retains the outer protocol

* url syntax
  * [URLUtils](https://documentation.b2c.commercecloud.salesforce.com/DOC2/topic/com.demandware.dochelp/DWAPI/scriptapi/html/api/class_dw_web_URLUtils.html?cp=0_16_2_29_28)
  * `$url('Controller-Function', 'type...as in cid, pid, cgid', 'query-string')`

* Bringing in a site catalog
  * [import / export catalog](https://documentation.b2c.commercecloud.salesforce.com/DOC2/topic/com.demandware.dochelp/ImportExport/CatalogObjectImportExport.html)

* Exporting a Master catalog filtered by just items in the site catalog
  * **RESEARCH** 

* Sharing data  — where / how to import
  * [import / export cheat sheet](https://documentation.b2c.commercecloud.salesforce.com/DOC2/index.jsp?topic=%2Fcom.demandware.dochelp%2FImportExport%2FImportExportObjectCheatsheet.html)

* Creating custom tags with `<ismodule>`
  * Invoke the custom tag inside an ISML template. ( NOTE the use of `<isinclude template="util/modules">`)
  * `Study Guide Cliff Notes pg 13`

```
<html ...>
<isinclude template="util/modules">
<head>
...
</head>
<body>
...
<mymoduletag myattr="howdy" />
</body>
</html>
```


* Search Indexes, incremental indexing & rebuilding
  * [incremental indexing](https://documentation.b2c.commercecloud.salesforce.com/DOC2/topic/com.demandware.dochelp/SearchandNavigation/Incrementalindexing.html)
  * If you add a custom attribute, what two ways can you rebuild the index?

* Sharing sites — where / how to import
  * [import docs](https://documentation.b2c.commercecloud.salesforce.com/DOC2/topic/com.demandware.dochelp/ImportExport/UsingSiteImportExporttoCopyInstances.html?resultof=%22%72%65%6d%6f%74%65%22%20%22%72%65%6d%6f%74%22%20%22%69%6d%70%6f%72%74%22%20)
  * Admin > Site Development > Site import and export
    * local : upload zip from local machine
    * remote : upload zip from remote networked machine (enter creds)

  * How to bring staging into sandbox


* Invalidating form element
  * FormElement.invalidateFormElement()
  * [docs](https://documentation.b2c.commercecloud.salesforce.com/DOC2/topic/com.demandware.dochelp/DWAPI/pipeletapi/html/api/pipelet.InvalidateFormElement.html?resultof=%22%69%6e%76%61%6c%69%64%61%74%65%66%6f%72%6d%65%6c%65%6d%65%6e%74%22%20%22%69%6e%76%61%6c%69%64%61%74%65%66%6f%72%6d%65%6c%22%20)
  * **RESEARCH THIS** Not clear if you can say something like `myForm.formId.invalidateFormElement()` or if you say `myForm.invalidateFormElement("formId")`
    * It seems like the docs say that the argument for invalidateFormElement is for an error message, but I'm unclear on this

* If you want to be able to issue unlimited gift cards what can you set for inventory
  * set to perpetual
  * [docs](https://documentation.b2c.commercecloud.salesforce.com/DOC2/topic/com.demandware.dochelp/DWAPI/scriptapi/html/api/class_dw_catalog_ProductInventoryRecord.html?resultof=%22%70%65%72%70%65%74%75%61%6c%22%20%22%70%65%72%70%65%74%75%22%20)

* Adding a form in an existing controller, what do you need?
  * `<action>`
  * add new key                                         

* renderTemplate syntax
```
isml.renderTemplate('helloworld', {
  Message: 'Hello, World!'
});
```

* isslot syntax - params for including on a homepage inside a content asset
```<isslot
  id             = id                                 \\required
  context        = "global" | "category" | "folder"   \\required
  context-object = context-object                     \\required for category or folder context
  description    = description                        \\required
  preview-url    = url                                \\optional for category or folder context
>
```

* [create a custom object with API](https://documentation.b2c.commercecloud.salesforce.com/DOC2/index.jsp?topic=%2Fcom.demandware.dochelp%2FDWAPI%2Fscriptapi%2Fhtml%2Fapi%2Fclass_dw_object_CustomObjectMgr.html&resultof=%22createcustomobject%22%20) — 
  * dw.object.CustomObjectMgr.createCustomObject(type, key)
  * `Study Guide Cliff Notes pg33`

* Setting up payments - Apple Pay
  * Apple Pay:
  * Merchant Tools > Site Preferences > Apple Pay

  * **RESEARCH** There are options for Apple Pay in Merchant Tools > Ordering > Payment Methods as well, but not sure which is the appropriate for how to enable/disable for particular countries

* Disable credit cards
  * Credit Cards: 
  * Merchant Tools > Ordering > Payment Methods

* correct URL for a sandbox site ( OCAPI )
  * note use of `/s/` in the url to specify the sandbox

* CSRF troubleshooting strategies
  * check that token is passed?
  * **RESEARCH**

* Logging errors 
  * Custom log files - custom-(prefix)-

* What should you do if logging reaches a quota?
  * refactor

* What would you use to make sure taxes are calculated correctly in the checkout ( OCAPI )?
  * [basket.calculate](https://documentation.b2c.commercecloud.salesforce.com/DOC2/topic/com.demandware.dochelp/DWAPI/scriptapi/html/api/class_dw_order_hooks_CalculateHooks.html?resultof=%22%62%61%73%6b%65%74%22%20%22%63%61%6c%63%75%6c%61%74%65%22%20%22%63%61%6c%63%75%6c%22%20)

* Ocapi - find a product in a product-listings … configuring a route
  * **RESEARCH**
  * the question lists some options like:
    * Inventory/**
    * Inventory/**
    * baskets/**
    * inventory specific search

* Sending form encoded data — SOAP, FTP, HTTP Form
  * HTTP Form

* Properties files syntax for locals
  * bundlename_local.properties
  * `account_en.properties`
  * `account_fr_FR.properties`

* Where are properties resources?
  * templates/resources

* If you convert pipeline to controller, then want to add debugging — controller debugger or script debugger
  * Script debugger

* multiple products as one product — set? Bundle ? How to create?
  * Product bundle: has its own SKU and price
  * Merchant Tools > Product and Catalogs > Products > Bundles tab

* Setting the local abbreviation on an order? Geolocation?
  * **RESEARCH** Do you use a custom attr or custom object, or can you use the built in geolocation attr on Object

* Business Manager > Content — what can be edited here ? (Assets…)
  * Content Assets, Folders, Images

* Checking the performance of a controller ?
  * Without network: Processing time
  * indicators to for controllers to focus on improving performance are : high average run time ( Average Time ) and high hits

* Performance, search refinements vs iterators, collections
  * **AVOID post processing**

* ProductSearchModel, ProductSearchHit ... best performance?
  * [docs](https://documentation.b2c.commercecloud.salesforce.com/DOC2/topic/com.demandware.dochelp/DWAPI/scriptapi/html/api/package_dw_catalog.html?resultof=%22%70%72%6f%64%75%63%74%73%65%61%72%63%68%6d%6f%64%65%6c%22%20)
  * **RESEARCH**

* Why is ProductSearchModel a good performant option?
  * **RESEARCH**

* Managing resources from an iphone without use of javascript?
  * use OCAPI or webDAV...?
  * **RESEARCH**