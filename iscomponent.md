## Docs
[iscomponent docs](https://documentation.b2c.commercecloud.salesforce.com/DOC2/topic/com.demandware.dochelp/ISML/iscomponent.html?cp=0_5_7_6_8)

## About

Allows dev to include output of pipeline in a page.

Like a [remote include](https://github.com/luciusBlueAcorn/B2C-exam/wiki/-isinclude---), except it allows for arbitrary attributes and can have a different caching policy than the included page

## syntax

`<iscomponent pipeline="pipeline_name" locale="locale_name" parameter="custom_param" />`

**locale** not required
**parameter** is a custom attr. You can have as many as you want or none.

**example**
```
<iscomponent pipeline ="Product-Show" productid="1234" name="Wide-screen television" /> 
```

**productid** and **name** are both custom parameters in this case