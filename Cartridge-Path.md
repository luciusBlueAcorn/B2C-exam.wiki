# Docs

[docs](https://documentation.b2c.commercecloud.salesforce.com/DOC2/topic/com.demandware.dochelp/SFRA/ConfiguringTheSFRACartridgePath.html Submit )
`Developing for Digital 1 2017 pg 18`

# How to Configure

1. Administration > Sites > Manage Sites > {{site}}
2. Settings
3. In the cartridge field, enter a colon separated list of your cartridge names
* cartridges to the left take precedence over those to the right
4. click apply

## Example

```
app_custom_mycartridge: plugin_applepay : app_storefront_base
```