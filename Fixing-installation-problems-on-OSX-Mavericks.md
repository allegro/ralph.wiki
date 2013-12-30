Problem
-------
``pip install ralph-assets`` doesn't compile on OSX Mavericks because `setproctitle` dependency fails on compilation step:

> In file included from src/spt_status.h:13:

> src/c.h:31:15: error: expected parameter declarator

> extern size_t strlcpy(char *dst, const char *src, size_t siz);

>              

> /usr/include/secure/_string.h:105:44: note: expanded from macro 'strlcpy'

>  __builtin___strlcpy_chk (dest, src, len, __darwin_obsz (dest))

Fixing
------

You can easily fix this, by setting following  environment variable:

> export CFLAGS=-D_FORTIFY_SOURCE=0

and add it to the .bashrc file. Compilation will be successfull now.