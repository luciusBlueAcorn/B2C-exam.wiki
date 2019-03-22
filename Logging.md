# Prompts
* Given existing code and a sandbox instance, enable and access logging category in Business Manager

* Given a logging task, write code that logs non-sensitive data to custom log files with different log levels

# Docs
[docs](https://documentation.b2c.commercecloud.salesforce.com/DOC2/topic/com.demandware.dochelp/ScriptProgramming/ConfiguringCustomLoggingCategories.html)

search the docs for `dw.system` to read about Logger

# About

* Log levels: fatal, Error, Warn, Info, Debug

* enable custom logging `Administration > Operations > Custom Log Settings`
* check out those tasty files @ `Administration > Site Development > Development Setup`
  * in the webDAV access section click the `Log files` link
* [log files](https://documentation.b2c.commercecloud.salesforce.com/DOC2/topic/com.demandware.dochelp/SiteDevelopment/UnderstandingLogFiles.html?cp=0_5_20)

## Creating categories

* heierarchical logging
  * ie. product.feed would also log to product category

1. Select Administration > Operations > Custom Log Settings
2. configure:
  a. category name
  b. log level
  c. click add
  d. check active
3. set custom log targets
  a. enter email address for fatal
  b. select log levels that are written to files
  c. view log messages in Log Center or Request Log Viewer in Storefront Toolkit

## Adding Logging to Scripts

```
var logToFileLib : Log = Logger.getLogger("ArchiveAndDeleteOldFiles");
logToFileLib.info('ArchiveAndDeleteOldFiles.ds: Deleting old archive or log file "' + archiveFile.fullPath + '".');
logToFileLib.error('ArchiveAndDeleteOldFiles.ds: Deleting old archive or log file "' + archiveFile.fullPath + '" failed! ('+e+')');
logToFileLib.debug('1. Line Item {0} with Tax Class {1} and Tax Rate {2}', lineItem.lineItemText, lineItem.taxClassID, lineItem.taxRate);
```

*when you call the method `getLogger(fileNamePrefix, category)` the first time a log file is created in the usual log directory `log/`


* dw.system.Logger or `require(dw/system/Logger)`
* `.getLogger(fileNamePrefix, category)` or `.getLogger(category)`
  * example `dw.system.Logger.getLogger('myCategory'); - logs to `log/Category.log`
  * example `dw.system.Logger.getLogger('myCategory.subCategory'); - logs to `log/myCategory.log` and `log/myCategory.subCategory`
  * example `dw.system.Logger.getLogger('custom-prefix', 'myCategory').debug('some string {0} with args');` - logs to `log/custom-prefix-myCategory.log`
