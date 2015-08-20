## Mapping a stack trace to source code

When software crash you will often get a stack trace and - provided debug information is available in the executable - the stack trace will show you the function call stack. That allows you to see what code was being executed when the crash occurred.

However, if debugging information is not available, the stack trace will only contain the addresses of the functions in the call stack and the modules where they reside, which, as such, is not particularly informative.

As an example, here is a stack trace without debug information.

    2015-07-07 07:57:00   Fatal: MaxScale received fatal signal 11. Attempting backtrace.
    2015-07-07 07:57:00     /usr/local/mariadb-maxscale/bin/maxscale() [0x542a98]
    2015-07-07 07:57:00     /lib64/libpthread.so.0(+0xf130) [0x7f105782f130]
    2015-07-07 07:57:00     /usr/local/mariadb-maxscale/modules/libMySQLBackend.so(+0x514b) [0x7f1038a1614b]
    2015-07-07 07:57:00     /usr/local/mariadb-maxscale/modules/libMySQLBackend.so(+0x318f) [0x7f1038a1418f]
    2015-07-07 07:57:00     /usr/local/mariadb-maxscale/bin/maxscale() [0x554a92]
    2015-07-07 07:57:00     /usr/local/mariadb-maxscale/bin/maxscale(poll_waitevents+0x616) [0x55435b]
    2015-07-07 07:57:00     /usr/local/mariadb-maxscale/bin/maxscale(main+0x1a10) [0x545563]
    2015-07-07 07:57:00     /lib64/libc.so.6(__libc_start_main+0xf5) [0x7f1056021af5]
    2015-07-07 07:57:00     /usr/local/mariadb-maxscale/bin/maxscale() [0x5418dd]

