## Docs
[ismodule docs](https://documentation.b2c.commercecloud.salesforce.com/DOC2/topic/com.demandware.dochelp/ISML/ismodule.html)

## About

A custom tag that defines an included template that can have user-defined attributes

## syntax

`<ismodule template="template_path" name="tag_name" attribute="attr_name" />`

**name** is the custom tag name. Declared without is prefix.

**atrribute** is a custom tag. You can have as many as you want or none.

**example**
```
<ismodule template = "TagExtension/background.isml"
name = "bgcolor"
attribute = "color">
<!--- tag usage --->
<isbgcolor color = "green">
```

The color attribute becomes accessible in the `background.isml` template as `${pdict.color}`