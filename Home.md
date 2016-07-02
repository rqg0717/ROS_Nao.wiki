# Welcome to the ROS_Nao wiki!



# Installation

1 Install apr-1.5.2.

```
cd apr-1.5.2`
./configure --prefix=/home/nao/apr
make
make install
```
2 Install apr-util-1.5.2.

```
cd ../apr-util-1.5.2
./configure --prefix=/home/nao/apr-util --with-apr=/home/nao/apr
make
make install
```
3 Install apache-log4cxx-0.10.0.

```
cd ../apache-log4cxx-0.10.0

./configure --prefix=/home/nao/log4cxx --with-apr=/home/nao/apr --with-apr-util=/home/nao/apr-util
```
**Note:** The first time you install log4cxx, you must modify the following source code.

+ nano src/main/cpp/inputstreamreader.cpp and add #include <string.h>
e.g.
```
#include <log4cxx/logstring.h>
#include <log4cxx/helpers/inputstreamreader.h>
#include <log4cxx/helpers/exception.h>
#include <log4cxx/helpers/pool.h>
#include <log4cxx/helpers/bytebuffer.h>
//add the following line
#include <string.h>
```

this will fix inputstreamreader.cpp:66: error: 'memmove' was not declared in this scope
make[3]: *** [inputstreamreader.lo] error 1

+ nano src/main/cpp/socketoutputstream.cpp and add #include <string.h>
e.g.
```
#include <log4cxx/logstring.h>
#include <log4cxx/helpers/socketoutputstream.h>
#include <log4cxx/helpers/socket.h>
#include <log4cxx/helpers/bytebuffer.h>
//add the following line
#include <string.h>
```

this will fix socketoutputstream.cpp:52: error: 'memcpy' was not declared in this scope


+ nano src/examples/cpp/console.cpp and add #include <string.h>, #include <stdio.h>.

```
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
//add the above lines
#include <log4cxx/logger.h>
#include <log4cxx/consoleappender.h>
#include <log4cxx/simplelayout.h>
#include <log4cxx/logmanager.h>
#include <iostream>
#include <locale.h>
```
this will fix:
console.cpp: In function 'int main(int, char**)':
console.cpp:58: error：'puts' no declaration
