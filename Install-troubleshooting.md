### ## Description

The RPM installation produced these errors:

_/sbin/ldconfig: /usr/local/sbin/lib/liblog_manager.so is not a symbolic link_

_/sbin/ldconfig: /usr/local/sbin/lib/libquery_classifier.so is not a symbolic link_

Then when I try to start I get the same error I got with 6.0.0:

_2014 05/21 13:39:26  Error : Unable to load library for module: readwritesplit_
                              _/usr/local/sbin/lib/libquery_classifier.so: undefined symbol: _Z9parse_sqlP3THDP12Parser_stateP19Object_creation_ctx._
_2014 05/21 13:39:26  Error : Unable to load Router module "readwritesplit"._
                              _Ensure that libreadwritesplit.so exists in one of the following directories :_
                              _- /usr/local/sbin/MaxScale/modules_
                              _- /usr/local/sbin/MaxScale/lib:_

### ## Solution