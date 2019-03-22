# Prompt

* Given a performance issue and sample code, determine the faulty cache configuration and identify the cause

# Docs

[configure the page cache](https://documentation.b2c.commercecloud.salesforce.com/DOC2/index.jsp?topic=%2Fcom.demandware.dochelp%2FSiteDevelopment%2FConfigurePageCache.html&resultof=%22cache%22%20%22cach%22%20)

`Developing for Digital 1 2007 pg93`


# About
* cache your pages as much as possible to minimize page download times

* if the <iscache> tag occurs multiple times in a template or its locally included templates, the shortest duration is used

* frequently changing pages benefit from a shorter caching period

## Params

* type = relative | daily
  * relative allowing for a certain period if time in minutes or hours
* varyby = "price_promotion"
  * a page should only by marked with the varyby property if the page is really personalized, otherwise performance will unnecessarily degrade
  * necessary for product pages since a customer belonger to a customer group might get special promotions that other customer groups don't get. While the ISML template is the same, the generated pages vary, and therefore caching every version of the page benefits performance


# Best Practices
* when using `<iscache />` - Caching statements are placed at the beginning of a template

* disable caching on sandboxes, development and staging environments. production is always on by default

* set cache on controller rather than templates
