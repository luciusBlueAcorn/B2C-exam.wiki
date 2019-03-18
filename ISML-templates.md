# Given a development Task, create ISML templates that use the following ISML functionality: local include, remote include, modules, and components

[isinclude docs](https://documentation.b2c.commercecloud.salesforce.com/DOC2/topic/com.demandware.dochelp/ISML/isinclude.html)

## Local include

`<isinclude template="template_path" />`

**example**
`<isinclude template="reporting/reportingUrls" />`

template = [directory]/[templatename]

* this points to `app_storefront_base/cartridge/templates/default/reporting/reportingUrls.isml`

## Remote include

`<isinclude url="url_path" />`

**example**

`<isinclude url="${URLUtils.url('Product-Show', 'pid', 'M123')}" />`

## About URLUtils

[URLUtils Docs](https://documentation.b2c.commercecloud.salesforce.com/DOC2/index.jsp?topic=%2Fcom.demandware.dochelp%2FISML%2Fisinclude.html&resultof=%22isinclude%22%20%22isinclud%22%20)

If search friendly URLs are enabled, this URLUtils method creates a pipeline URL with a search friendly URL

If search friendly URLS are notenable, this mthod creates a Commerce Cloude Digital URL `("/on/demandware.store/...")`

Search friendly URLs are only generated fro certain pipeline names

These search friendly pipeline names are

* Product-Show with a `pid` - URL for a product
* Product-ShowInCategory with a `cgid` and `pid` - URL for a product shown in a specific category
* Search-Show with a `cgid`- URL for a category
* Search-Show with a `pid` - URL for a product
* Search-ShowContet with a `fid` - URL for a folder
* Page-Show with a `cid` - URL for a content page

### URL Parameters

* pid - product id
* cgid -  category id
* fid - folder id
* cid - content id