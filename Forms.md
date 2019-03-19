## Docs
[docs](https://documentation.b2c.commercecloud.salesforce.com/DOC2/topic/com.demandware.dochelp/Forms/WorkingWithForms.html?cp=0_5_9)

## About

* create HTML forms with templates and controllers
* form definitions allow you to persist form data during a session and store it in system objects or custom objects

## Modify the appearance

* use a form definition for localization
* use the form template for styling

## Add Validation and CSRF protection

## Use bindings to process fields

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

### SFRA Form Example

```
/**
 * A simple form controller.
 *
 */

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