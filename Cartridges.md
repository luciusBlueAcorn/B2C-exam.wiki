# PROMPT

Can create cartridges to add reusable functionality to a site

# DOCS

[docs](https://documentation.b2c.commercecloud.salesforce.com/DOC2/topic/com.demandware.dochelp/SiteDevelopment/Cartridges.html?resultof=%22%63%61%72%74%72%69%64%67%65%22%20%22%63%61%72%74%72%69%64%67%22%20)

`Developing for Digital 1 Module 3`

# ABOUT

* a mechanism for packaging and deploying program code and data

* used to extend business functionality or integrate with external systems

* provide a directory structure

Can contain

* pipelines
* controllers
* templates
* scripts
* form definitions
* static content
* WSDL files

`\cartridges\storefront_core` - core functionality
`\cartridges\storefront_controllers` - functionality implemented with controllers
`\cartridges\storefront_pipelines` - functionality implemented with pipelines

### Three Layers

1. Storefront Reference Architecture Core Code - Base Cartridge containing core storefront functionality and features
2. Plugin cartridges - enhance the base functionality by integrating additional features, such as Link Partner cartridges, Apple Pay, wish list payment integrations, etc
3. Branding cartridges - containing branding and custom functionality specific to your storefront

# Configuration

[register your cartridge](https://documentation.b2c.commercecloud.salesforce.com/DOC2/topic/com.demandware.dochelp/SiteDevelopment/RegisterYourCartridge.html)

* configure which cartridges are in use by entering a list of those cartridges in Business Manager

1. Administration > Sites > Manage Sites > {{site}}
2. Settings
3. In the cartridge field, enter a colon separated list of your cartridge names
* cartridges to the left take precedence over those to the right
4. click apply

## Example

```
app_custom_mycartridge: plugin_applepay : app_storefront_base
```


2. click apply

# Adding a Custom Cartridge

[docs](https://documentation.b2c.commercecloud.salesforce.com/DOC2/topic/com.demandware.dochelp/SFRA/AddingCustomCartridges.html?resultof=%22%63%61%72%74%72%69%64%67%65%22%20%22%63%61%72%74%72%69%64%67%22%20)

1. create a folder for your project, navigate there
2. install `sgmf-scripts` node `npm install sgmf-scripts`
3. `sgmf-scripts --createCartridge app_custom_storefront`

Created directories:
```
├── cartridges
    └── app_custom_storefront
        └── cartridge
               ...
├── dw.json
├── node_modules
└── package.json
```

## After you create your custom cartridge

* Upload your code
* Add the cartridge to the cartridge path
* disable page caching
* generate search indexes
  * Merchant Tools > Search > Search Indexes , click Rebuild
* view the storefront

# Cartridge Path

### PROMPT

Given the code for a storefront site, add the correct sequence of cartridge names to the provided cartridge path

### Docs
[docs](https://documentation.b2c.commercecloud.salesforce.com/DOC2/topic/com.demandware.dochelp/SFRA/ConfiguringTheSFRACartridgePath.html)

`Developing for Digital 1 2017 pg 18`

# Cartridge Types
1.DW Storefront Cartridge - new SF cartridge contains a copy of default SG cartridge available in SG demo site package
2. DW Cartridge - use to build site specific reusable functionality, when there are multiple site in a production instance
  * create when functionality is: generic / reusable, integration to an external system, specific to a localized site

# LINK Cartridges
* predefined digital cartridges that integrate external web services with storefron
* example : payment processors (Paypal), tax (Avalara)
* enabled by config settings in business manager