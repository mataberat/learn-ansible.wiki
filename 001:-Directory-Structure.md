# Directory Structure

The directory structure of this repository is separate every file as their usage. I separate the `config files`, `playbooks`, `roles` and `inventories`. Because I hope that it will make it easier to understand and manage the repository.

## Description of Directory

`platform` is a directory for store Vagrantfile that I will use for testing the deployment on my local machine. The vagrant machine doesn't run an ansible provisioning at the first booting. It just runs provisioning from a bash script written on `user-bootstrap.sh` script.

`provisioning` is a directory for store my `ansible config`, `inventory`, `playbook`, and `roles`.

`provisioning/ansible-cfg/` is a directory for store my ansible config file. This ansible config is information of where is the inventory, roles, and vault file is stored. I separate this because there will be many configs if I want to test the playbook to deploy on different machine group.

`provisioning/inventory` is a directory for storing my inventory. I separated the inventory into `group_vars` (will be using `host_vars` soon).

`provisioning/roles` is a directory for storing my ansible roles.

`ssh` is a directory for storing my sample of ssh pubkey that will be used by `user-management` role.

### Project tree
 * platform
   * default-test
     * Vagrantfile
   * user-bootstrap.sh
 * provisioning
   * ansible-cfg
     * config1
     * config2
   * inventory
     * inventory1
       * group_vars
         * all.yaml
         * group.yaml
       * hosts
     * inventory2
       * group_vars
         * all.yaml
       * hosts
   * playbook
   * roles
     * roles1
     * roles2
 * ssh
   * user1@vagrant
   * user2@vagrant
 * vault-file