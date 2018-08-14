## Contributions to the Ansible Module
### Overview
Lightweight Sites is a project at CERN that enables the quick setup of new sites on the grid. During GSoC, I contributed to this project by implementing an Ansible module that would perform level 1 configuration. In addition, I contributed to a helper package - SIMPLE Grid YAML Compiler - that would generate the level 1 specification document (YAML) to be used by the Ansible module. Lastly, I also contributed to an Ansible module for level 2 configuration which would replace YAIM configuration.

### Level-1 configuration Video
[![Level-1 configuration Video](http://img.youtube.com/vi/8nQiVRUNa6A/0.jpg)](http://www.youtube.com/watch?v=8nQiVRUNa6A)
### List of Contributions
* https://github.com/WLCG-Lightweight-Sites/wlcg_lightweight_sites_ansible_module/pull/5
* https://github.com/WLCG-Lightweight-Sites/simple_grid_yaml_compiler/commits/master?author=tarang98
* https://github.com/WLCG-Lightweight-Sites/wlcg_lightweight_site_wn_pbs/pull/5/commits/a303443adc9331d3e73ae7d95d01c5b5bbf8f78c

### TODO
While level 1 configuration is 100% complete, level 2 configuration would require additional YAIM functions to be implemented in Ansible. To access the remaining YAIM functions for level 2 configuration, the steps in the video must be followed. The other functions are in the /opt/glite/yaim/functions/ directory in the Docker container.
### Contributions to other SIMPLE Grid Project Repositories
* [SIMPLE Grid YAML Compiler](https://github.com/WLCG-Lightweight-Sites/simple_grid_yaml_compiler/commits/master?author=tarang98)
* [Torque WN Level-2 Configurations](https://github.com/WLCG-Lightweight-Sites/wlcg_lightweight_site_wn_pbs/pull/5/commits/a303443adc9331d3e73ae7d95d01c5b5bbf8f78c)
* [WLCG Ansible Module](https://github.com/WLCG-Lightweight-Sites/wlcg_lightweight_sites_ansible_module/pull/5)

### Blogpost
https://gist.github.com/tarang98/9deb88d279d6c789b71d049737589a19