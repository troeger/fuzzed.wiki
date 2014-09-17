## Developer HowTo

Thanks for being interested in this project. We would love to have you on-board. 

All active developers are on the central [mailing list](mailto:fuzzed@lists.nclmail.de). Don't hesitate to ask for help. We also organize Google Hangouts from time to time, just drop us a note if you want to be invited.

The recommend development platform is [[Vagrant|https://www.vagrantup.com]]. Please make sure that it is installed and properly working on your machine. We also support Mac OS X as native development environment for the web application, if you prefer to not have virtual machines in use. 

After cloning the repository, the first step is `vagrant up`. This will take significant time, since not only the VM is prepared, but also all software dependencies are installed via [[Ansible|http://www.ansible.com/home]]. When this was successful, the next step is to enter the VM (``vagrant ssh``) and to run ``scons all`` the build all static parts of the project.

If this was successful, the next step is to run ``scons run.server``. From this point, you should be able to use the web application on your machine. With a second SSH login into the machine, you can also ``scons run.backend`` to have analysis and simulation services available. Please check the [[architecture|FuzzEdArchitecture]] description page for further details.
 
