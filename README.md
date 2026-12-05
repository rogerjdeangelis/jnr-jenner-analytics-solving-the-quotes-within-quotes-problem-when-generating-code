# jnr-jenner-analytics-solving-the-quotes-within-quotes-problem-when-generating-code
Jenner Analytics solving the quotes within quotes problem when generating code
    /*---
    c:/utl/jnr-jenner-analytics-solving-the-quotes-within-quotes-problem-when-generating-code.sas
    ---*/

    Jenner Analytics solving the quotes within quotes problem when generating code

    Too long to post; see
    https://tinyurl.com/2v7k2zrf
    https://github.com/rogerjdeangelis/jnr-jenner-analytics-solving-the-quotes-within-quotes-problem-when-generating-code

    Some applications add a backtic to help with this problem, but
    this algorithm uses repeated quotes.

    Problem:
    Given the macro variable  

    %let ttl=Title "old style macro quote functions still work '&sysdate'";

    /*--- I want to quote the entite title statement.                     ---*/
    /*--- Note doubling and tripling of quotes. Needed for a datastep     ---*/
    %put %qquote(&ttl);  

    /*---"Title ""old style macro quote functions still work '05DEC26'""" ---*/

    data qqs;
      ttl=%qquote(&ttl);  
      putlog ttl=;
      date = scan(ttl,2,"'");
      putlog date=;
    run;

    ttl=Title "old style macro quote functions still work '05DEC26'"
    date=05DEC26

    /**************************************************************************************************************************/
    /* MACRO QQOTE                                                                                                            */
    /**************************************************************************************************************************/

    filename ft15f001 "c:/otojnr/qqote.sas";
    parmcards4;
    %macro qquote(txt)/des="quote a macro string with embedded single and double quotes";
       %local q1 q2;
       %let q1 = %qsysfunc(translate(&txt, %str(%"%'), %str(%"%'))); 
       %let q2 = %qsysfunc(translate(%qsysfunc(quote(&q1)), %str(%"%'), %str(%"%')));
       %unquote(&q2)
    %mend qquote;
    ;;;;
    run;

    /**************************************************************************************************************************/
    /* LOG                                                                                                                    */
    /**************************************************************************************************************************/

    NOTE: Copyright (c) 2026 Jenner Analytics Ltd., London, England.
    NOTE: Jenner v1.5.134 (build v1.5.134+86a674749d.20261203T053913Z)
          Licensed to Roger DeAngelis, Serial 3BF7B3E6.
    NOTE: Option VALIDVARNAME changed to UPCASE.
    NOTE: Option FORMCHAR changed to |----|+|---+=|-/\<>*.
    NOTE: DATA _null_

    autoexec started  05DEC2026:13:08:41

    NOTE: DATA elapsed:
      wall  0.00 seconds
      cpu   0.00 seconds
    NOTE: Library WORKX assigned path=d:/wpswrkx.
    NOTE: Library LIBRARY assigned path=d:/wpswrkx.
    NOTE: DATA WORKX.CLASS

    NOTE: Processing inline DATALINES (19 lines)

    NOTE: The data set WORKX.CLASS has 19 observations and 5 variables.
    NOTE: DATA elapsed:
      wall  0.01 seconds
      cpu   0.00 seconds
    NOTE: DATA _null_

    LOG:  05DEC2026:13:08:41

    NOTE: DATA elapsed:
      wall  0.00 seconds
      cpu   0.00 seconds
    NOTE: Option SASAUTOS changed to c:/otojnr.
    NOTE: DATA _null_

    autoexec completed  05DEC2026:13:08:41

    NOTE: DATA elapsed:
      wall  0.00 seconds
      cpu   0.00 seconds
    1             %let ttl=Title "old style macro quote functions still work '&sysdate'";
    2
    3              /*--- I want to quote the title and extract the date using a datastep ---*/
    4              /*--- Note doubling and tripling of quotes. Needed for a datastep     ---*/
    5              %put %qquote(&ttl);
    6
    7              /*---"Title ""old style macro quote functions still work '05DEC26'""" ---*/
    8
    9              data qqs;
    10               ttl=%qquote(&ttl);
    11               putlog ttl=;
    12               date = scan(ttl,2,"'");
    13               putlog date=;
    14             run;
    "Title ""old style macro quote functions still work '05DEC26'"""
    NOTE: DATA WORK.QQS

    ttl=Title "old style macro quote functions still work '05DEC26'"
    date=05DEC26

    NOTE: The data set WORK.QQS has 1 observations and 2 variables.
    NOTE: DATA elapsed:
      wall  0.00 seconds
      cpu   0.00 seconds
