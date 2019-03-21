# PROMPT

Has knowledge of how the elements of a B2C Commerce Digital site interact

# PLATFORM

## DOCS

[Salesforce B2C Commerce](https://documentation.b2c.commercecloud.salesforce.com/DOC2/topic/com.demandware.dochelp/GettingStarted/Platformoverview.html?resultof=%22%72%65%61%6c%6d%22%20)

`Developing for Digital 1 Module 1`

## POD

a self contained DW Hardware cluster that spawns a large number of virtual customer instances in a multi-tier service environment

* hosted in a third party data center
  * data center hosts the eCDN (stores and serves all static content)

* partitioned into REALMS, which are associated with a given customer

* 3 Layers: Web(how info is presented, server, adapter, page cache), Application (business logic), Database(store info, handles data request)

## REALM

* includes a primary instance group (PIG), secondary instance group (SIG)
* can contain one or more eCommerce Sites
* each DW customer is allocated one or more realms

### PIG

**primary instance group**

* Production - live instance
* staging - instance for configuration, data enrichment, data import and uploading code to prepare it for testing in develop
  * can more data to production or development thru data replication
* Development - devs can test processess without impacting production

### SIG

**secondary instance group**

* 5 or more sandboxes (max 47)
* small footprint, less performant

## Commerce Cloud

underlying resources used to run your instances and live site that are managed by Salesforce

## Business Mananger

* every DW instance has a BM

* merchants and evs can manage admin tasks

## Site Genesis

* DW sample reference site

* full featured ecommerce site

* can import SG into each instance in your SIG

  * Can overwrite data and existing attributes into a sandbox which contains a custom site
  * DO NOT IMPORT SiteGenisis into PIG
  * import into a empty sandbox before importing custom site

### Sharing Data

Catalog Types: Master Catalogs, Site Level (storefront catalog)

* your site must have only one site catalog, but can have many master catalogs