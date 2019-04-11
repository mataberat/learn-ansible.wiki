# Directory Structure

The directory structure of this repository is separate every file as their usage. I separate the `config files`, `playbooks`, `roles` and `inventories`. Because I hope that it will make it easier to understand and manage the repository.

## Description of Directory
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
