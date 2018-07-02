The KernelCI project has several GitHub repositories and some forks. 

The repositories used actively in KernelCI development are:

* [kernelci-backend](https://github.com/kernelci/kernelci-backend) contains the API code (http://api.kernelci.org), it can be installed using the ansible playbook distributed in the repository [kernelci-backend-config](https://github.com/kernelci/kernelci-backend-config)

* [kernelci-frontend](https://github.com/kernelci/kernelci-frontend) contains the website code (http://kernelci.org), it can be installed using the ansible playbook distributed in the repository [kernelci-frontend-config](https://github.com/kernelci/kernelci-frontend-config)

* [kernelci-build](https://github.com/kernelci/kernelci-build) contains all the scripts to build the kernels in production KernelCI and the code for other jenkins jobs needed to build the tarballs used by the lava tests. Never send a pull request to this repository directly, instead send your changes to the repository [kernelci-build-staging](https://github.com/kernelci/kernelci-build-staging)

* [kernelci-doc](https://github.com/kernelci/kernelci-doc). The only purpose of this repository is to enable the wiki that you're reading now and for having a place to add the images and other files.

* [kci_admin](https://github.com/kernelci/kci_admin) contains kci a tool to help with various KernelCI admin operations, such as managing API tokens.

Other repositories that are kept around for supporting the development of KernelCI:

* [buildroot](https://github.com/kernelci/buildroot) It's a fork of the official buildroot repository, it contains the code used to generate the buildroot images hosted at https://storage.kernelci.org/images/rootfs/buildroot/

* [builder-config2](https://github.com/kernelci/builder-config2) Ansible playbook with configuration for kernel builders of the kernelci.org infrastructure. The files containing the secrets (passwords, etc) are hosted encrypted in the repository [builder-config-data](https://github.com/kernelci/builder-config-data)
 
TODO:
* https://github.com/kernelci/kernelci-docker
* https://github.com/kernelci/lava-docker
* https://github.com/kernelci/lava-slave-docker
* https://github.com/kernelci/pkg-lava-dispatcher (fork, is this still used ?)
* https://github.com/kernelci/lava-server (fork, still used?)
* https://github.com/kernelci/lava-dispatcher (fork, still used?)
* https://github.com/kernelci/pkg-lava-server (fork, still used?)
* https://github.com/kernelci/kernelci-reports-config
* https://github.com/kernelci/kernelci-reports
* https://github.com/kernelci/builder-config (obsolete and replaced by builder-config2?)
* https://github.com/kernelci/cli-examples
* https://github.com/kernelci/lava-kernel-tests
* https://github.com/kernelci/kernelci-storage-config
* https://github.com/kernelci/kernelci-storage
* https://github.com/kernelci/kernel-bugs
