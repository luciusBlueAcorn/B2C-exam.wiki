## Prompts

* Given localization requirements, implement and enhance templates, form definitions, static files, properties files, and persistent object attributes to ensure that localized pages are displayed as expected

* Given a requirement, modify the appearance of a form, add validation and CSRF protection, and use bindings to process fields

* Can use the Forms Framework to control the validation, rendering, and storing of consumer-entered values

## Docs
[docs](https://documentation.b2c.commercecloud.salesforce.com/DOC2/topic/com.demandware.dochelp/Forms/WorkingWithForms.html?cp=0_5_9)

## About

* create HTML forms with templates and controllers
* form definitions allow you to persist form data during a session and store it in system objects or custom objects

## Modify the appearance

* use a form definition for localization
* use the form template for styling

## Localizing

### changing structure

* same form name, different structure or field for different locales

**Folder Structure**

* in cartridge folder

```
forms
	default
		billingaddress.xml
	it_IT
		billingaddress.xml
	ja_JP
	billingaddress.xml
```

### Localizing Resources

* example

` ${Resource.msg('label.input.login.email', 'login', null)}`

English points to `app_storefront_base/cartridge/templates/resources/login.properties`

`label.input.login.email=Email`

French points to `app_storefront_base/cartridge/templates/resources/login_fr_FR.properties`

`label.input.login.email=E-mail`

* first param - key (aka localized string value to use)
* second param - bundleName (aka name of properties file)
* third param - default Message, or if null - use the key itself if key not found in any resource bundle


## localizing Static files

* structure

```
/cartridges
  /static
    /default
       /css
       /images
   /fr
      /css
     /images
```

## Add Validation and CSRF protection

### by attribute

```
<field formid="email" label="contactus.email.label" type="string" mandatory="true" regexp="^[\w.%+-]+@[\w.-]+\.[\w]{2,6}$" max-length="50"/>
```

**mandatory** requires the field
**regex** determines the content

### by function

```
<field formid="password"
       label="label.password"
       type="string"
       range-error="resource.customerpassword"
       validation="${require('~/cartridge/scripts/forms/my_custom_script.ds').my_custom_validation(formfield);}"
```

### CSRF

* Cross-Site Request Forgery protection

* use csrfProtection.validateAjaxRequest

* example:

```
server.post(
    'Login',
    server.middleware.https,
    csrfProtection.validateAjaxRequest,
    function (req, res, next) {
        var data = res.getViewData();
        if (data && data.csrfError) {
            res.json();
            return next();
        }
);
```

## Use bindings to process fields

[docs](https://documentation.b2c.commercecloud.salesforce.com/DOC2/topic/com.demandware.dochelp/Forms/ObjectBindingwithForms.html?cp=0_5_9_1_1)
```
<group formid="customer">
	<field formid="firstname" label="forms.profile.001" type="string" mandatory="true" binding="firstName" max-length="50"/>
</group>
```

* `firstname` field is bound to `firstName` property in business object

* in ISML:

`<isinputfield formfield="${pdict.CurrentForms.profile.customer.firstname}" type="input">`

* in the background when the user changes the input field value and submits the page, the the Forms Framework use the UpdateObjectWithForm pipelet to copy the values in the form instance to the corresponding business object using the same binding object

## Form Definition

* describes the data you need from the form, the validation and system objects you want to store the data in
* xml model
* stored in `cartridge/form/default`
* .xsd file
example:

```
<?xml version="1.0"?>
<form xmlns="http://www.demandware.com/xml/form/2008-04-19">
	<field formid="nickname" label="Nickname:" type="string" mandatory="true" max-length="50" />
	<action formid="submit" valid-form="true"/>
	<action formid="cancel" valid-form="false"/>
</form>
```

### SFRA Form Controller Example

```
'use strict';
var server = require('server');
var URLUtils = require('dw/web/URLUtils');

server.get(
 'Start', server.middleware.http, function (req, res, next) {
    var actionUrl = URLUtils.url('SFRAFormResult-Show');
 var SFRAhelloform = server.forms.getForm('SFRAFormDef');
 SFRAhelloform.clear();

   res.render('SFRAFormTemplate', {
       actionUrl: actionUrl,
       SFRAhelloform: SFRAhelloform
   });
 next();
});

module.exports = server.exports();
```

* `server.forms.getForm` points to the SFRAFormDef form definition above, creates an empty JSON using that structure
* `actionUrl` sets the route to call for the form submit action
  * connected in form def by `<action formid="submit" />`
  * connected in the form template by `<form action="${pdict.actionUrl}" method="POST">`
  * points to the Form Result controller `server.post('Show', ....`

### SFRA Form Template example
```
var assets = require('*/cartridge/scripts/assets.js');
assets.addCss('/css/helloform.css'); 
assets.addJs('/js/helloform.js'); </isscript>--->

<div class="hero slant-down login-banner">
	<h1>SFRA Hello World Form</h1>
</div>

<!--- --->
<div class="card">
	<form action="${pdict.actionUrl}" class="login" method="POST"
		name="SFRAHelloForm">

		<div class="form-group required">
			<label> Nickname: </label> <input type="input" id="nickname"
				class="form-control" name="nickname">
		</div>

		<button type="submit" class="btn btn-block btn-primary">Submit</button>
		<button type="submit" class="btn btn-block btn-primary">Cancel</button>
	</form>
</div>
```

### SFRA Form Result

```
'use strict';
var server = require('server');
var URLUtils = require('dw/web/URLUtils');


server.post('Show', server.middleware.http,
  function(req, res, next) {

  var nickname = req.form.nickname;

  res.render('SFRAResultTemplate', {
    nickname : nickname});
   next();
  });

module.exports = server.exports();
```

* after the form is submitted, form data is available as part of `req.form`
* res.render points to the form result ISML template

### Form Result Template

```
<<!--- TEMPLATENAME: SFRAResultTemplate.isml --->
<iscontent type="text/html" charset="UTF-8" compact="true" />
<!doctype html>
<head></head>
<body>
<h1>Hello World Form Result</h1>
<p>Nice to meet you, ${pdict.nickname}.</p>
</body>
</html>
```

### SGJC Form Controller Example

```
'use strict';

var app = require('app_storefront_controllers/cartridge/scripts/app');
var guard = require('app_storefront_controllers/cartridge/scripts/guard');
var ISML = require('dw/template/ISML');
var URLUtils = require('dw/web/URLUtils');

function start() {
	app.getView({
	    ContinueURL: URLUtils.https('HelloForm-HandleForm')
	    }).render('helloform');
}

function handleForm() {
    app.getForm('helloform').handleAction({
        cancel: function () {
            app.getForm('helloform').clear();
            response.redirect(URLUtils.https('Home-Show'));
        },
        submit: function () {
        	app.getView().render('helloformresult');
        }
    });
}

/** Shows the template page. */
exports.Start = guard.ensure(['get'], start);
exports.HandleForm = guard.ensure(['post'], handleForm);
```

## Saving Form Data

* the `route:beforeComplete` event is used to store form data

```
var profileForm = server.forms.getForm('profile');

if (profileForm.valid) {
this.on(route.BeforeComplete', function() {
 var formInfo = res.getViewData;
 Transaction.wrap(function () {
   status = customer.profile.credentials.setPassword(formInfo.newPassword, formInfo.currentPassword, true);
 });
}
```