## Developer HowTo

Thanks for being interested in this project. We would love to have you on-board. 

All active developers are on the central [mailing list](mailto:fuzzed@lists.nclmail.de). Don't hesitate to ask for help. We also organize Google Hangouts from time to time, just drop us a note if you want to be invited.

The recommend development platform is [[Vagrant|https://www.vagrantup.com]] together with [[Ansible|http://www.ansible.com]]. Please make sure that both are installed and properly work on your machine. We also support Mac OS X as native development environment for the web application, if you prefer to not have virtual machines in use. In this case, you still need Ansible on your machine. 

After cloning the repository, the first step is to setup the virtual machine for development:

    vagrant up

This will take significant time, since not only the VM is prepared, but also all software dependencies are installed via [[Ansible|http://www.ansible.com/home]]. 

Ansible will ask your for a passphrase. You will get this from the developers, so that you can rely on our OAuth credentials for logging in during development. 

When this was successful, the next step is to enter the VM and to run SCons for building all static parts of the project:

    vagrant ssh
    scons frontend backend

If this was successful, you can already start the Django development web server:

    scons run.server

From this point, you should be able to use the frontend on your machine. With a second SSH login into the machine, you can also have analysis and simulation services available by running:

    scons run.backend 

Please check the [[architecture|FuzzEdArchitecture]] description page for further details.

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

## Avoiding Vagrant

If you want to clutter your system with native tools for development, you can also run Ansible directly on your host to install all prerequisites:

    ansible-playbook -i ansible/inventories/local_dev ansible/site.yml 

If this works for you, then feel free to continue with the SCons build steps described above. If not, please send us your Ansible task patches.