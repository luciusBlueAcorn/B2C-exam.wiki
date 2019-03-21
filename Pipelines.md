## Docs

[working with pipelines](https://documentation.b2c.commercecloud.salesforce.com/DOC2/topic/com.demandware.dochelp/SiteDevelopment/WorkingwithPipelines.html?resultof=%22%70%69%70%65%6c%69%6e%65%22%20%22%70%69%70%65%6c%69%6e%22%20)

`Developing for Digital 1 Module 4`

## Prompt

Can describe the behavior of pipelines in existing sites or LINK cartridges

## About

* a logical model of a particular business process (like a flowchart)

* store in XML in file system
  * `\cartridgename\cartridge\pipelines`
* defined within context of a cartridge
* *note* when a pipeline with the same name exists on two cartridges, the first one found in the path is used
* can include: script nodes, pipelets, elemts that interact with subpipelines (call node, jump node), elements that facilitate flow control (decision, join, loop)
* Model is Digital Script (a proprietary server side variation of JS)
* View is ISML Template
* Controller is the pipeline

## Create a pipeline
[pipeline building blocks](https://documentation.b2c.commercecloud.salesforce.com/DOC2/topic/com.demandware.dochelp/SiteDevelopment/PipelineBuildingBlocks.html?resultof=%22%70%69%70%65%6c%69%6e%65%22%20%22%70%69%70%65%6c%69%6e%22%20%22%6e%6f%64%65%73%22%20%22%6e%6f%64%65%22%20)

* need at least one start node and one interaction node
* ![](https://documentation.b2c.commercecloud.salesforce.com/DOC2/topic/com.demandware.dochelp/SiteDevelopment/images/studiobuttonstart.gif)May have multiple **start nodes** - but each name must be unique
  * begins the logical branch of a pipeline 
  * configurations
    * name - used in pipeline call
    * call mode - specifies the accessibility from the browser (public, private)
    * secure connection required
* ![](https://documentation.b2c.commercecloud.salesforce.com/DOC2/topic/com.demandware.dochelp/SiteDevelopment/images/studiobuttoninteraction.gif)**interaction nodes** - specify a template to display in browser, use when a request requires a page as a response
  * config
    * dynamic template - true (variable containing a template name), false (path to template)
* ![](https://documentation.b2c.commercecloud.salesforce.com/DOC2/topic/com.demandware.dochelp/SiteDevelopment/images/studiobuttontransition.gif)**transition node** - creates a transition between two nodes