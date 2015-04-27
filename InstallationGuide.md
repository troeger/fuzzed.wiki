The installation is possible with Ansible:

* We assume you got a running Vagrant with a Dev environment.
* Perform the packaging of your version with `scons package`.
* Create a file for your environment in ansible/inventories/<envname>. Check the ansible/inventories/template file for the correct syntax.
* Drop the host-specific settings in file ansible/host_vars/<hostname>. Check the ansible/host_vars/template file for an example.
* Run ansible-playbook -i ansible/inventories/<envname> ansible/production.yml.

The Ansible scripts are designed for an Ubuntu 12.04 LTS 32-bit installation.