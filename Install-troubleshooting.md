## ldconfig giving errors: is not a symbolic link
### Description

The RPM installation produced these errors:

_/sbin/ldconfig: /usr/local/sbin/lib/liblog_manager.so is not a symbolic link_

_/sbin/ldconfig: /usr/local/sbin/lib/libquery_classifier.so is not a symbolic link_

Then when I try to start I get the same error I got with 6.0.0:

_2014 05/21 13:39:26  Error : Unable to load library for module: readwritesplit_
                              _/usr/local/sbin/lib/libquery_classifier.so: undefined symbol: _Z9parse_sqlP3THDP12Parser_stateP19Object_creation_ctx._

_2014 05/21 13:39:26  Error : Unable to load Router module "readwritesplit"._
                              _Ensure that libreadwritesplit.so exists in one of the following directories :_

_\- /usr/local/sbin/MaxScale/modules_

_\- /usr/local/sbin/MaxScale/lib_

# Authentication errors

For all authentication erros, executing the following query will show what MaxScale sees and could help you understand if some grants are missing.

```
SELECT
    user.user AS user,
    user.host AS host,
    user.password AS password,
    concat(user.user,user.host,user.password,user.Select_priv,IFNULL(db,'')) AS userdata,
    user.Select_priv AS anydb,
    db.db AS db
    FROM mysql.user LEFT JOIN mysql.db
    ON user.user=db.user AND user.host=db.host
    WHERE user.user IS NOT NULL;
```

From 1.4.0 onwards, the following query is used.

```
SELECT DISTINCT
    user.user AS user,
    user.host AS host,
    user.password AS password,
    concat(user.user,user.host,user.password,
      IF((user.Select_priv+0)||find_in_set('Select',Coalesce(tp.Table_priv,0)),'Y','N') ,
      COALESCE( db.db,tp.db, '')) AS userdata,
    user.Select_priv AS anydb,
    COALESCE( db.db,tp.db, NULL) AS db
    FROM
    mysql.user LEFT JOIN
    mysql.db ON user.user=db.user AND user.host=db.host LEFT JOIN
    mysql.tables_priv tp ON user.user=tp.user AND user.host=tp.host
    WHERE user.user IS NOT NULL AND user.user <> ''"
```

IF you are suspecting some users are lacking permissions, execute the following and check that the right grants are given.

```SHOW GRANTS FOR user@IP```

Executing `SHOW GRANTS` though MaxScale will tell you which user and which grans are being used.

## Access denied errors for user root!
If you want to connect as root, you need to set enable_root_user=1 in the service declaration within your MaxScale.cnf.

## Access denied for user@localhost
If you have added your users with wildcard host in mysql, you may try the localhost_match_wildcard_host=1 option in the service declaration within your MaxScale.cnf. Also read the MaxScale documentation regarding permissions.

## Access denied on databases/tables containing underscores
There seems to be a bug for databases containing underscores. Connect as root and use "SHOW GRANTS FOR user".

> GRANT SELECT ON `my\_database`.* TO 'user'@'%' <-- bad

> GRANT SELECT ON `my_database`.* TO 'user'@'%' <-- good

If you got a grant containing a escaped underscore, you can add the `strip_db_esc=true` parameter to the service to automatically strip escape characters or just replace the grant with a unescaped one.

If you have a lot of grants you want to update, you can use the pt-show-grants utility from percona toolkit like that:

`pt-show-grants -pyourpw | grep '\_' | sed 's/\_/_/g' > fixedgrants.sql`

after reviewing fixedgrants.sql, you can apply them.

## Error 23: Too many open files

This is a common error when system limits for open files is too low. The fix to this is to increase the limits.

### SysV

Edit the values in `/etc/security/limits.conf`.

### Systemd

Add `LimitNOFILE=<number of files>` under the `[Service]` section in `/usr/lib/systemd/system/maxscale.service`