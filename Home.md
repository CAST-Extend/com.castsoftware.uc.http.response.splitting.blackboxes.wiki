Welcome to the com.castsoftware.uc.http.response.splitting.blackboxes wiki!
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
This extension provides a blackbox file defining additional `header manipulation methods` from several frameworks not covered by the standard configuration. The extension defines these methods as target for `[cast#lib]Network.redirect`.

<a name="situation"></a>
# In what situation should you install this extension?
When your JEE application uses Servlet API or HTTP client to add or reset HTTP Reponse header, or other libraries having similar methods, and you want to enable User input check Data flow analyzer with accurate results for the rule **Avoid HTTP response splitting** (formerly (AIP < 8.3.16) reported as part of **Avoid cross-site scripting DOM vulnerabilities**).   

How can one notice such a configuration is required ?
When a `header manipulation method` is listed in the SecurityAnalyzer.log after the message :    
**`2018-11-17 11:14:52,870 WARN  SecurityAnalyzer.BlackboxDynamic BlackboxInputsAndTargets Method without implementation:`**    
   

**List of supported libraries and classes** (partial support) for the last release :    

| Library name             | interface/class package name                                       |promoted in AIP since V.|
| -------------------------|:------------------------------------------------------------------ |:---------------------- |
| Servlet API              | javax.servlet.http.HttpServletResponse                              | 8.3.16 |
| Servlet API              | javax.servlet.http.HttpServletResponseWrapper                       | 8.3.16 |
| Apache HttpClient        | org.apache.http.HttpMessage (and classes implementing)              | 8.3.33 |
| Apache HttpClient        | org.apache.http.HttpRequest (and classes implementing)              | not yet |
| Apache HttpClient        | org.apache.http.HttpEntityEnclosingRequest (and class implementing) | not yet |
| .Net System.Web          | System.Web.HttpResponse                                             | 8.3.16  |
| System.Net.Http          | System.Net.Http.Headers.HttpHeaders                                 | not yet |
| System.Net.Http          | System.Net.Http.Headers.HttpContentHeaders                          | not yet |
| System.Net.Http          | System.Net.Http.Headers.HttpRequestHeaders                          | not yet |
| System.Net.Http          | System.Net.Http.Headers.HttpResponseHeaders                         | not yet | 
| Apache commons-httpclient| org.apache.commons.httpclient.methods.GetMethod                     | not yet | 
| Spring framework         | org.springframework.http.HttpHeaders                                | 8.3.33 | 
| Spring framework         | org.springframework.web.socket.WebSocketHttpHeaders                 | not yet | 
| OkHttp                   | com.squareup.okhttp.Response                                        | 8.3.33 |   
| OkHttp v3                | okhttp3.Headers$Builder                                             | 8.3.33 | 
| OkHttp v3                | okhttp3.Request$Builder                                             | 8.3.33 | 
| OkHttp v3                | okhttp3.Response$Builder                                            | 8.3.33 | 
| OkHttp v3                | okhttp3.Request.Builder                                             | 8.3.33 | 
| RestSharp (.Net)         | RestSharp.IRestRequest, RestSharp.RestRequest                       | 8.3.33 | 
| kevinsawicki/http-request| com.github.kevinsawicki.http.HttpRequest                            | not yet |

**Upside** (not yet implemented)

| Library name             | class package name                                               | status   |
| -------------------------|:---------------------------------------------------------------- |:-------- |
| Spring                   | wrappers of Http clients other than org.springframework.http.HttpHeaders  | not yet defined|          
| OkHttp v3 .Net           | Square.OkHttp3.Headers+Builder.Add(System.String)...             | not yet defined| 
| Apache commons-httpclient| classes other than GetMethod (defined in 2.4.0)                  | not yet defined| 
| Apache HttpComponents AsyncClient| org.apache.httpcomponents.httpasyncclient.XXXX           | not yet defined| 
| Jetty :: Asynchronous HTTP Client| org.eclipse.jetty.jetty-client.XXXX                      | not yet defined| 
| Servlet 4.0              | Interface javax.servlet.http.PushBuilder                         | not yet defined| 
| Google HTTP Client Library   | Class com.google.api.client.http.HttpHeaders                 | not yet defined| 
| JavaMail API             | Class javax.mail.internet.MimeMessage, method setSubject         | not yet defined| 
| Akka Http                | akka.http.javadsl.model.HttpRequest (addHeader, addHeaders)      | not yet defined| 
| Reactive Extension (Rx) Adaptor for Netty| io.reactivex.netty.protocol.http.client.HttpRequestHeaders | not yet defined| 
| Reactive Extension (Rx) Adaptor for Netty| io.reactivex.netty.protocol.http.client.HttpResponseHeaders| not yet defined| 
| JAX-RS Jersey            | javax.ws.rs.core.Response.ResponseBuilder (header, link,replaceAll,variant)| not yet defined| 
| JAX-RS Restlet           | Class org.restlet.data.Header                                     | not yet defined| 
| JAX-RS RESTeasy          | Class org.jboss.resteasy.core.Headers, org.jboss.resteasy.specimpl.ResteasyHttpHeaders, org.jboss.resteasy.client.jaxrs.internal.ClientRequestHeaders... | not yet defined| 



and more to come as soon as reported by observation in the field as well as systematic researches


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
1) Check that the custom blackbox named **`http_response_splitting_addon_2.1.0`** (version will vary) has been loaded correctly as follow:              

2018-11-27 23:27:46,500 INFO  CastIL.Application AddBlackbox Adding blackbox   
...    to be completed after first test


2) Check that the search **Process flaw 4 of 20 : HTTP Response Splitting** has couple of entrypoints (the number of calls to HTTP Response splitting target methods (addHeader, setHeader,...). This is the number of flaw searches.     
**`Tested= 0 entrypoints, Found= 0 flaws`**     would be the sign that either the application does not use any header manipulation method directly, or that the blackbox did not apply correctly.


<a name="expect"></a>
# What results can you expect?

Flaw search for QR **Avoid HTTP response splitting** (formerly (AIP < 8.3.16) reported as part of **Avoid cross-site scripting DOM vulnerabilities**) will be enabled for JEE applications using HTTP header manipulation methods. 

Starting with AIP 8.3.16, this quality rule has been renamed `Avoid HTTP response splitting`, for CWE-113, with a basic set of targets (see table above, with last column mentionning which method has been promoted in Core AIP, and which one is not).

<a name="rules"></a>
## List of quality rules

none


<a name="KnownIssues"></a>
# Known issues

- none

<a name="Limitations"></a>
# Limitations and potential enhancements

- methods other than addHeader, setHeader,... could be defined as collection     
- test with 8.3.16 should be done ASAP, to check the compatibility (there is an override in definition, that could lead to some loading problem).       

<a name="RNs"></a>
## Release Notes

## Version 2.1.0 Release Notes
* Initial publication
*  Define 6 target methods for 2 classes of Servlet API and Apache Http Client

## Version 2.2.0 Release Notes
* Added more methods and classes for Apache Http Client
* Added 2 methods for System.Web.HttpResponse (.NET)
* TESTS in progress onsite @ acme.mx

## Version 2.3.0 Release Notes
* Added more classes implementing the various Apache HttpClient interfaces
* TESTS TOBE onsite @ acme.mx
* ==> TESTS KO on this release : blackbox file is not valid :        
2019-10-20 10:23:09,629 INFO  CastIL.Blackboxes.BlackBoxHelper Validate Validating http_response_splitting_addon_2.3.0      
2019-10-20 10:23:09,638 WARN  CastIL.Blackboxes.BlackBoxHelper Load Exception while loading blackbox:     
System.ArgumentException: An item with the same key has already been added.     
   at System.ThrowHelper.ThrowArgumentException(ExceptionResource resource)     
   at System.Collections.Generic.Dictionary`2.Insert(TKey key, TValue value, Boolean add)      
   at CastIL.Blackboxes.BlackBoxType.CompatibilityMode()     
   at CastIL.Blackboxes.BlackBoxHelper.Load(Stream stream)     
2019-10-20 10:23:09,641 WARN  CastIL.Blackboxes.BlackBoxHelper LoadBlackboxesRecursively Error while loading blackbox     


## Version 2.4.0 Release Notes
* Added class org.apache.commons.httpclient.methods.GetMethod     
* Added class org.springframework.http.HttpHeaders     
* Added class org.springframework.web.socket.WebSocketHttpHeaders     
* Added class System.Net.Http.Headers.HttpHeaders and 3 subclasses (HttpContentHeaders, HttpRequestHeaders, HttpResponseHeaders) for .NET    
* As of 10-20 , TEST KO  : blackbox file loading KO.     

## Version 2.4.7 Release Notes
* TESTED OK for loading.    
*  However, not all definitions documented in 1st table are present.    
*  class org.springframework.http.HttpHeaders is OK      

## Version 2.4.10 Release Notes
* TESTED OK for loading.  
* Added OkHttp and OkHttp v3
* However, not all definitions documented in 1st table are present.  

## Version 2.4.12 Release Notes
* TESTED OK for loading.    
* Valid till 8.3.15 --> Updated plugin.nuspec of com.castsoftware.uc.http.response.splitting.blackboxes to forbid download from 8.3.16 and onwards.    

## Version 2.5.0 Release Notes
* Added RestSharp (in 'new' extension only)

## Version 2.6.0 Release Notes
* Added kevinsawicki/http-request 

## Version 2.7.0 Release Notes
* Added okhttp3.Request.Builder along with existing classes of okhttp3