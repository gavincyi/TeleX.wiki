## Introduction

This page covers how the user interface of the bot works and the message flow between the user and the bot. Developers should read this page to set up the user interface.

## Message flow

### Query

|User &lt;-----------------------------------&gt; Bot|Bot &lt;------------------------------&gt; Channel|
|:---:|:---:|
|*/Query*<br>--------------------------------------&gt;||
|**AskQuery**<br>&lt;--------------------------------------||
|*Free Text (Query)*<br>--------------------------------------&gt;||
|**AskConfirmQuery**<br>&lt;--------------------------------------||
|*/Yes*<br>--------------------------------------&gt;||
|**ConfirmQuery**<br>&lt;--------------------------------------|**BroadcastQuery**<br>--------------------------------------&gt;|

### Response

|User &lt;-----------------------------------&gt; Bot|Bot &lt;--------------------------------&gt; Target|
|:---:|:---:|
|*/Response*<br>--------------------------------------&gt;||
|**AskTargetID**<br>&lt;--------------------------------------||
|*Free Text (Target ID)*<br>--------------------------------------&gt;||
|**AskResponse**<br>&lt;--------------------------------------||
|*Free Text (Response)*<br>--------------------------------------&gt;||
|**AskConfirmResponse**<br>&lt;--------------------------------------||
|*/Yes*<br>--------------------------------------&gt;||
|**ConfirmResponse**<br>&lt;--------------------------------------|**BroadcastResponse**<br>--------------------------------------&gt;|

<pre>
-----------                          -----------
|  User   |                          |   Bot   |
-----------                          -----------
    |             /Response               |
    |------------------------------------>|
    |
    |
    |
    |
    |

     



</pre>