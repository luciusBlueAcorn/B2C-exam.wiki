## Prompts

* Given code that violates documented best practices, identify the issues and modify the code to conform to best practices including performance and scalability

## Cartridges

* Create unit tests for models
* check for possible naming collisions
* don't override pdict variables
*don't delete properties off the pdict
* don't replace something in pdict with something else with a different signature

## Controllers

Only require modules when you need them, not at the top of a module

## iscache

Caching statements are placed at the beginning of a template

disable caching on sandboxes, development and staging environments. production is always on by default

the **varby** param should only be used on personalized pages (like a product page with multiple variations that may change due to the user group)

when possible, handle caching in controller, not ISML

## iscomment

include an initial comment that describes the purpose, the requirements and the effect of a template from both a business point of view and a tech point of view


## isinclude

add includes that affect the whole page to the top of the template

## Continuous Integration

[docs](https://documentation.b2c.commercecloud.salesforce.com/DOC2/topic/com.demandware.dochelp/WhitePaper/ContinuousIntegration.html?cp=0_5_23)

* use with a combo of automated unit tests to improve software dev quality

* use a server to implement continuous quality control processes - integration tests, static and dynamic tests, measure and profile performance, extract and format documentation from the source code

* continuous delivery - short dev cycles

* continuous deployment - relies on automatic tests and auto deploys

## Search Indexes

confine your searchable attributes to the minimum number necessary for customer searches. Searchable attributes contribute greatly to the size of search indexes


## Performance

Compress static files

Schedule jobs outside heavy traffic hours

set web server timeouts

monitor and diagnose with analytics, custom logs and profiler

control center provides statistical graphs to help monitor the storefront's overall resource consumption
