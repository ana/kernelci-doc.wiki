For setting up a local development instance, you'll need to install the following services:

* KernelCI frontend 
* KernelCI backend along with the KernelCI storange
* KernelCI Jenkins
* LAVA

For installing the KernelCI services on docker containers there is a solution being worked on at https://github.com/lucj/kernelci-docker/

Another solution, tested under Debian 9 (Stretch) using several VM is documented below. This setup assumes that you have several VM in the same network with DNS short names. It should be possible to install all the services in the same VM using different ports for nginx.
The DNS name for every VM / service are:

* **lava** (for LAVA
* **frontend **(for kernelci frontend)
* **backend** with a second CNAME **storage** (for the kernelci backend and for the storage of builds logs and files)
* **ci** for jenkins
