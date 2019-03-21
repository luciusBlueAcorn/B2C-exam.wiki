## Prompts

* Given a business requirement, use OCAPI Shop and Data APIs to enable interoperability with an external system

* Can use Open Commerce APIs and Web Services

## Resources

[Docs](https://documentation.b2c.commercecloud.salesforce.com/DOC2/topic/com.demandware.dochelp/OCAPI/19.3/usage/OpenCommerceAPI.html?cp=0_12)

[webinar](https://xchange.demandware.com/docs/DOC-50839)


## About

RESTful API to use outside of digital instance

When using the digital instance, you use Commerce Cloud

## Types

1. Shop API - storefront interaction
2. Data API - server to server integrations (almost everything BM provides)
3. Meta API - getting info about available OCAPI resources

## OCAPI API Explorer
* testing tool

* documentation tool

## APPLICATIONS
### SHOP API application
1. Endless Aisle
2. Customer Service Center
3. Pinterest Buyable Pinds
4. Mobile shopping applications

### DATA API applications
1. Business Manager
2. CMS/ERP/PIM/CRM, server to server integrations
3. Continuous Integration


## Syntax
 production base url: https://host/dw/api_type/
 other instances base URL: https://instance-client.demandware.net/s/site_id/dw/api-type/

*api_type* is shop, data or meta
*host* is the production site host name
*instance-client* is usually the subdomain for the staging, dev, or sandbox instance
*site_id* is the identifier of the site

## Extended URL Syntax

version identifier format: `vYEAR_RELEASE`

* base_url/version_id/resource_type - multiple resources
* base_url/version_id/resource_type/identifier - individual resource
* base_url/version_id/resource_type/action - executes a specific action for a resource

## METHODS

* GET
* HEAD - returns headers
* DELETE
* PUT - create, update or replace (not available on production or staging, unless done with an override)
* PATCH - partial resource update
* POST
* OPTIONS - returns available operations

## LOCALIZATION

provide **parameter** "locale" or **header** "Accept-Language"

## AUTHENTICATION

### JWT

after authentication, you get a token

### OAuth2.0

used in cases where JWT does not fit
1. Data API for server to server communication
2. Shop API or Data API when Business Manager user interacts with the system

*request a token, lasts for 30 min, use token in further requests as `Authorization` in header

**To get a biz manager token**
header
*user
*password
*(encoded in base64)

body
*grant_type 

## CONFIGURATION

* CLient ID needed for all Calls - available in the sandbox, need to create your own on primary instances

`Administration > Site Dev > Open Commerce API Settings`
* configure access to resources on Shop or Data for clients
* can configure caching time

## CUSTOMIZATION

### HOOKS

* called before or after the HTTP method execution
* defined in hooks.json
  * `catridges > scripts > hooks.json`
  * example : 
```
{
  "name": "dw.ocapi.shop.customer.beforePATCH",
  "script": "./hooks/customer_hooks.js"
}
```
  * path is relative
  * example in `./hooks/customer_hooks.js`
  * fires when a PATCH HTTPS call is made to `{{shop_url}}/customers/{{customer_id}}`
  * check api docs for SHOP for available OCAPI hooks and parameters
```
 function beforePatchCustomer(customer, customerInput) {
  // can contact an eternal system here
  // or check a field, for example
  // or change an input, for example
  return new Status(Status.OK);
 }

  function modifyGETResponse(customer, customerResponse) {
    customerResponse.c_myString = "howdy";
    return new Status(Status.OK);
  }

exports.beforePATCH = beforePatchCustomer;
exports.modifyGETResponse = modifyGETResponse;
```

**NOTE** OCAPI custom parameter syntax is `c_customParam`
**NOTE** custom attributes can be added on the fly




