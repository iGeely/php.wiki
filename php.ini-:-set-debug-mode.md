# Where is php.ini ?
%php -i |head
phpinfo()
PHP Version => 7.2.15-0ubuntu0.18.04.1

System => Linux jack-HP 4.15.0-23-generic #25-Ubuntu SMP Wed May 23 18:02:16 UTC 2018 x86_64
Build Date => Feb  8 2019 14:54:22
Server API => Command Line Interface
Virtual Directory Support => disabled
Configuration File (php.ini) Path => /etc/php/7.2/cli
Loaded Configuration File => /etc/php/7.2/cli/php.ini
Scan this dir for additional .ini files => /etc/php/7.2/cli/conf.d

# What is the current conf ?
\<\?php
  print "hello php!";

  phpinfo();
\?\>