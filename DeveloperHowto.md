## Developer HowTo

Thanks for being interested in this project. We would love to have you on-board. 

All active developers are on the central [mailing list](mailto:fuzzed@lists.nclmail.de). Don't hesitate to ask for help. We also organize Google Hangouts from time to time, just drop us a note if you want to be invited.

All dependencies are installed with [[Ansible|http://www.ansible.com]]. Please make sure that it is installed on your local machine.  

### Option 1: Ansible + Vagrant + VirtualEnv (recommended) 

The recommend development platform is [[Vagrant|https://www.vagrantup.com]] together with Ansible. In this setup, you can develop both the fronted parts (FE) and backend parts (BE) of the project.

After cloning the repository, the first step is to setup the virtual machine for development:

    vagrant up

This will take significant time, since not only the VM is prepared, but also all software dependencies are installed via [[Ansible|http://www.ansible.com/home]]. 

When this was successful, the next step is to enter the VM and to run SCons for building all static parts of the project:

    vagrant ssh
    scons frontend backend

If this was successful, you can already start the Django development web server:

    ./manage.py runserver

From this point, you should be able to use the frontend on your machine. Use the URL http://vagrant.fuzzed.org:8000, which points to the local address of the Vagrant machine on your computer. 

With a second SSH login into the machine, you can also have analysis and simulation services available by running:

    scons run.backend 

Please check the [[architecture|FuzzEdArchitecture]] description page for further details.

### Option 2: Ansible + VirtualEnv  

In this setup, you can only work on the fronted parts (FE), but don't need a virtual machine. We try to pollute your developer machine as less as possible by using VirtualEnv wherever it is possible.

After cloning the repository, run the following command:

    ansible-playbook -i ansible/inventories/localdev ansible/dev.yml 

If the installation was finished, you need to prepare the environment before starting the Django Dev Server:

    source ~/fuzzed_venv/bin/activate
    export DJANGO_CONFIGURATION=Dev
    ./manage.py runserver

The setup steps are done automatically in the Vagrant option.

### Login

The start page should have a *Developer Login* link right below the OAuth login logos, which works without Internet connectivity.  The OAuth login logos are broken by default, since you need [[OAuth2 credentials|OAuth2Cred]] to be configured for that.

If your working on a staging machine, a valid option is to get an OpenID from somewhere such as https://openid.stackexchange.com.

### Common problems

**Vagrant has problems mounting the shared folders !**

Upgrade to the very last VirtualBox >= 4.3.12. Make sure that you use the Uninstall script beforehand, and re-create all VM's to get the latest guest additions:

    https://www.virtualbox.org/wiki/Download_Old_Builds_4_3
    http://download.virtualbox.org/virtualbox/4.3.8/
    https://github.com/mitchellh/vagrant/issues/3341

**The Vagrant box has no internet connectivity !**

In the Vagrantfile, uncomment the following lines, then re-provision:

    config.vm.customize ["modifyvm", :id, "--natdnshostresolver1", "on"]
    config.vm.customize ["modifyvm", :id, "--natdnsproxy1", "on"]

**The Ansible installation of Python packages demands a SUDO passphrase !**

All Python packages are expected to work in a VirtualEnv, so a SUDO passphrase should not be needed.
We saw this problem when using relative paths for the *virtualenvpath* variable, such as *./fuzzed_venv/*. 
Try an absolute path here.
