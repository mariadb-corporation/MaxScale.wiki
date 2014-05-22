## Description

The RPM installation produced these errors:

/sbin/ldconfig: /usr/local/sbin/lib/liblog_manager.so is not a symbolic link

/sbin/ldconfig: /usr/local/sbin/lib/libquery_classifier.so is not a symbolic link

Then when I try to start I get the same error I got with 6.0.0:

2014 05/21 13:39:26  Error : Unable to load library for module: readwritesplit
                              /usr/local/sbin/lib/libquery_classifier.so: undefined symbol: _Z9parse_sqlP3THDP12Parser_stateP19Object_creation_ctx.
2014 05/21 13:39:26  Error : Unable to load Router module "readwritesplit".
                              Ensure that libreadwritesplit.so exists in one of the following directories :
                              - /usr/local/sbin/MaxScale/modules
                              - /usr/local/sbin/MaxScale/lib:

## Solution