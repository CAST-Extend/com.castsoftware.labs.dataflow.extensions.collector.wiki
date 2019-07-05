Welcome to the com.castsoftware.labs.dataflow.extensions.collector wiki!

>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#AIPcompatibility)
- [Supported DBMS servers](#SupportedDBMS)
- [Configuration instructions](#Configuration)
- [Operation instructions](#Operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#Analysis)
   - [Checks to be performed upon analysis](#Checks)
- [What results can you expect?](#expect)
   - [List of quality rules](#rules)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#Limitations)
- [Release Notes](#RNs)

<a name="introduction"></a>
# Introduction 
This extension automates the collection of CAST extensions usefull in the context of Dataflow on-boarding.    
It defines a set of dependencies to each UC and Labs extensions usefull in the context of Dataflow on-boarding. 

<a name="situation"></a>
# In what situation should you install this extension?
When you want to enable User input check data flow Security analyzer for your .Net or JEE application, and want to benefit from the numerous UC and Labs extensions dedicated to dataflow on-boarding, that may fit your applications' needs.

<a name="AIPcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with **all AIP versions from 8.3.3** and above, and will be also in future versions.

<a name="SupportedDBMS"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS2 and CSS3 | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)    | 


<a name="Configuration"></a>
# Configuration instructions

Once registered, this extension is integrated to the normal process of CAST analysis.

<a name="Operation"></a>
# Operation instructions

<a name="preparation"></a>
## Source preparation and analysis configuration instructions
Follow the process described in [Dataflow SME kit](https://extend.castsoftware.com/V2/packages/com.castsoftware.labs.dataflow.sme.kit)

<a name="Analysis"></a>
## Analysis processing

Analysis will be conducted as follow:       
Follow the process described in [Dataflow SME kit](https://extend.castsoftware.com/V2/packages/com.castsoftware.labs.dataflow.sme.kit)

<a name="Checks"></a>
## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the logs described below:     
**SecurityAnalyzer.log**     



<a name="expect"></a>
# What results can you expect?

Collection of extensions will be easied.

<a name="rules"></a>
## List of quality rules

none


<a name="KnownIssues"></a>
# Known issues
* None 

<a name="Limitations"></a>
# Limitations and potential enhancements
* None 

<a name="RNs"></a>
## Release Notes

## Version 2.1.0 Release Notes
* Initial publication
* Collects X extensions

## Version 2.1.1 Release Notes
* Collects X + 1 extensions

## Version 2.1.2 Release Notes
* Fixed issue with Server Manager , see https://jira.castsoftware.com/browse/SCRAIP-34924

## Version 2.1.3 Release Notes
* Adding new extension in the collection : com.castsoftware.uc.http.response.splitting.blackboxes

## Version 2.1.4 Release Notes
* Removed Dataflow SME kit extension from the dependencies, since it prevent to select the collector in Manage Extensions dialog, due to the nature of Dataflow SME kit (not installable by ServMan).    

## Version 2.2.0 Release Notes
* Adding new extension in the collection : com.castsoftware.labs.dataflow.for.sql.sanitization

## Version 2.2.1 Release Notes
* New fixed iconURL, to allow display in Extension Downloader

## Version 2.3.0 Release Notes
* Adding new extension in the collection : com.castsoftware.uc.msmq.blackboxes

## Version 2.4.0 Release Notes
* Adding new extension in the collection : com.castsoftware.uc.ibm.mq.blackboxes