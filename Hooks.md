## Prompts

* Given a use case, extend functionality with a hook that is not previously defined in hooks.json

## Docs
[docs](https://documentation.b2c.commercecloud.salesforce.com/DOC2/topic/com.demandware.dochelp/SFRA/SFRAHooks.html?resultof=%22%68%6f%6f%6b%73%22%20%22%68%6f%6f%6b%22%20)

## About

functionality to be called at a specific point in the app flow or at a specific event

Two Flavors: OCAPI, Custom

## Hook Definition

* in package.json

```
{
   "hooks": "./cartridge/scripts/hooks.json"
}
```

* hooks.json example

```
{
    "hooks": [
        {
            "name": "dw.ocapi.shop.basket.calculate",
            "script": "./hooks/cart/calculate.js"
        },
        {
            "name": "app.payment.processor.default",
            "script": "./hooks/payment/processor/default"
        },
        {
            "name": "app.payment.processor.basic_credit",
            "script": "./hooks/payment/processor/basic_credit"
        },
        {
            "name": "app.validate.basket",
            "script": "./hooks/validateBasket"
        },
        {
            "name": "app.custom",
            "script": "./hooks/custom"
        }
    ]
}
```

### Calling a custom Hook Example

```
return dw.system.HookMgr.callHook('app.custom', 'handleThisHook', argObj);
```

### Hook definition

the above call hits a js file that looks something like

```
exports.handleThisHook = function(argObj) {
// business logic
}
```

### OCAPI Hooks

[OCAPI](https://github.com/luciusBlueAcorn/B2C-exam/wiki/OCAPI)