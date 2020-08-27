# Setup the IDEs

We will describe the setup IntelliJ IDE for developing the java server as well as IntelliJ's PhPStorm for the php development.


## PhP-Storm

In order to debug the php files of our plugin, we will rebuild the full Ilias with our plugin on our local disk. For this follow the steps:

1. Download and unpack the ilias into a directory ILIAS_LOCAL (see e.g. [Ilias Releases](https://docu.ilias.de/goto_docu_pg_116805_35.html) )

2. Create the directories where the plugin should go: ILIAS_LOCAL/Customizing/global/plugins/Modules/TestQuestionPool/Questions/

3. Create a softlink in the above folder that maps the plugin folder **assProgQuestion** into it. Note: Under windows you can use **mklink \d LINKNAME DIRECTORY_TO_LINK**.

4. Open Php-Storm and make a new project by specifying the directory ILIAS_LOCAL.

5. Go to the menu **File / Settings**, then to **Languages & Frameworks / PHP / Servers** and create a new server. Specify the localhost with ip **127.0.0.1** and port **8080** and select xdebug if it is not. You also need to specify the path mapping. On the left is the local directory ILIAS_LOCAL and on the right you have to enter the absolute path on the server which is for our setup **/var/www/html**.

6. Next we configure a debug configuration. Go to the menu **Run / Edit configurations** and create with the plus sign a new **PHP Remote Debug** configuration. We recommend to turn off the filtering for specific debug connections.

7. PHP Storm should now be ready to debug your php code when you start the debugging setup that we just created.

## Java IDE

To setup the remote debugging you need to create a run configuration for the RunServer class. You have to pass to the VM the **security file** (see *jepi / gradingServer / run.sh*). The program options is the **port** (default=1234) and the **ip address** over which the ilias system sends you the requests (under windows try the ip of the standardswitch when you run ipconfig).