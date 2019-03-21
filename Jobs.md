## Docs

[Jobs](https://documentation.b2c.commercecloud.salesforce.com/DOC2/topic/com.demandware.dochelp/Jobs/JobCreationManagement.html?resultof=%22%6a%6f%62%73%22%20%22%6a%6f%62%22%20)

## Prompt

Can create and manage jobs using the job scheduler

## About

* automate routine tasks or long-running processes, such as importing and exporting data, replicating data or code, or building a search index

## Creating Jobs

[creating jobs docs](https://documentation.b2c.commercecloud.salesforce.com/DOC2/topic/com.demandware.dochelp/Jobs/CreatingJobs.html)

* create at least one flow, select the steps to execute in each flow
* can use out of the box system job steps when available

1. Administration > Operations > Jobs
2. click new job
3. enter an id and description
4. click create
5. optionally schedule the job to run on a specific date or recurring basis, also optionally prevent modifying a resource
6. add at least one flow
  a. click job steps
  b. can add set of sibling flows
  c. for each set of sibling flows, specify either parallel or sequential processing
  d. can add a sequential flow
  e. can specify the site by selecting Organization and selecting specific sites
7. Add steps to the flows
  a. on the job steps tab, select the flow where you want to add a step
  b. click Configure a step, and select a step
  c. configure the step parameters
  d. select whether this job execute when a job is restarted
  e. select error handling
  f. click assign

## Manage Jobs

* View Job History
  * Administration > Operations > Job History
* monitor job stats
  * Administration > Operations > Job statistics

## Job Manager

[job manager docs](https://documentation.b2c.commercecloud.salesforce.com/DOC2/topic/com.demandware.dochelp/OrderManagement/Administration/Utilities/JobManager.html?resultof=%22%6a%6f%62%73%22%20%22%6a%6f%62%22%20)

**NOTE** This pertains to Operations

* lets you set up and schedule new jobs, as well as manage existing jobs

* Click Jobs in the Utilities accordion menu

### Immediate Job Launcher

* queues the job to run
* Run Once Now - the drop down list includes all jobs that are eligible to run
* Attach File and Run Now - includes only import jobs that are eligible to run, allows you to load a new data source file for the current run of the job

### Job Summary Section

* includes the new job control and lists of all currently configured jobs by status