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
* System object attributes

* When to use session scope

* Use of [guard](https://github.com/luciusBlueAcorn/B2C-exam/wiki/Javascript-Controllers#about-guard)

* Link in content asset to product page
  * $url()$ - creates an absolute url that retains the outer protocol

* url syntax
  * [URLUtils](https://documentation.b2c.commercecloud.salesforce.com/DOC2/topic/com.demandware.dochelp/DWAPI/scriptapi/html/api/class_dw_web_URLUtils.html?cp=0_16_2_29_28)
  * `$url('Controller-Function', 'type...as in cid, pid, cgid', 'query-string')`

* Bringing in a site catalog
  * [import / export catalog](https://documentation.b2c.commercecloud.salesforce.com/DOC2/topic/com.demandware.dochelp/ImportExport/CatalogObjectImportExport.html)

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

* Sharing sites — where / how to import
  * [import docs](https://documentation.b2c.commercecloud.salesforce.com/DOC2/topic/com.demandware.dochelp/ImportExport/UsingSiteImportExporttoCopyInstances.html?resultof=%22%72%65%6d%6f%74%65%22%20%22%72%65%6d%6f%74%22%20%22%69%6d%70%6f%72%74%22%20)
  * Admin > Site Development > Site import and export
  * local : upload zip from local machine
  * remote : upload zip from remote networked machine (enter creds)


* Invalidating form element
  * FormElement.invalidateFormElement(message)


* If you want to be able to issue unlimited gift cards what can you set for inventory
  * set backorderable flag

* Adding a form in an existing controller — do you add an `<action >` or `<submit>` ??
  * `<action>`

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
    * use to set the your site preferences
  * Merchant Tools > Ordering > Payment Methods
    * use to configure apple pay (countries, min max amount)

* Disable credit cards
  * Credit Cards: 
  * Merchant Tools > Ordering > Payment Methods

* Logging errors 
  * Custom log files - custom-(prefix)-

* Ocapi - find a product in a product-listings … configuring a route
  * /product_lists/{list_id}/items/{item_id}	Retrieves an item from a public product list.

* Sending form encoded data — SOAP, FTP, HTTP Form
  * HTTP Form

* Properties files syntax for locals
  * bundlename_local.properties
  * `account_en.properties`
  * `account_fr_FR.properties`

* If you convert pipeline to controller, then want to add debugging — controller debugger or script debugger
  * Script debugger

* multiple products as one product — set? Bundle ? How to create?
  * Product bundle: has its own SKU and price
  * Merchant Tools > Product and Catalogs > Products > Bundles tab

* Setting the local abbreviation on an order? Geolocation?
  * Order.customerLocaleID
  * Order.getCustomerLocalID

* Business Manager > Content — what can be edited here ? (Assets…)
  * Content Assets, Folders, Images

* Checking the performance of a controller ?
  * Main metric is average response time
  * indicators to for controllers to focus on improving performance are : high average run time and high hits

* Performance, search refinements vs iterators, collections
  * oddly worded question about code improvement, probably pointing to apply a filter to the request rather than hand rolling one
  * "Don't iterate over variants of a master on a search result page"

## TOTAL UNKNOWNS

* performance / scalable : search hits... query for all products


