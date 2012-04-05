### Overview for newbs
Git is source control tool used to pull the latest Rebar and ChicagoBoss source code. Rebar is a build tool used by ChicagoBoss.
### Windows Instructions
Download Erlang Windows Install from http://www.erlang.org/download.html

Install Erlang and add erlang BIN directory to your path

Download and install Git from http://code.google.com/p/msysgit/downloads/list

Using command line git or GUI git, clone the latest ChicagoBoss source code:

`git clone git://github.com/evanmiller/ChicagoBoss.git`

`cd chicagoboss`

`windows-make.bat` or `windows-make.bat all` it's a same thing

`windows-make.bat app PROJECT=helloworld` to create an empty helloworld project

`cd ..\helloworld`

`start-server.bat` replaces ./init-dev.sh on Windows, a Windows Erlang window will open where you can type all ChicagoBoss commands. 

In the command prompt, `rebar compile` works due to the rebar.cmd in the helloworld and ChicagoBoss directory.


### Latest Rebar 
It is recommended to use the latest rebar and rebar.cmd with ChicagoBoss:

`git clone git://github.com/basho/rebar.git`

`cd rebar`

`bootstrap.bat`

`copy rebar ..\chicagoboss`

`copy rebar.cmd ..\chicagoboss`