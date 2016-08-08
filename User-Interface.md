## Introduction

This page covers how the user interface of the bot works and the message flow between the user and the bot. Developers should read this page to set up the user interface.

## Message flow

### Query

<pre>
  <b>User                                         Bot</b>
                       /Query
  -----------------------------------------------------&gt;

                       AskQuery
  &lt;-----------------------------------------------------

                     Free text (Query)
  -----------------------------------------------------&gt;

                    AskConfirmQuery
  &lt;-----------------------------------------------------

                         /Yes
  -----------------------------------------------------&gt;

                      ConfirmQuery
  &lt;-----------------------------------------------------
</pre>