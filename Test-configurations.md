All the test plan configuration is contained in a YAML file: [`test-configs.yaml`](https://github.com/kernelci/lava-ci/blob/master/test-configs.yaml)

There are several sections in this file to describe the main following things:

* file systems
* device types
* test plans
* test configurations

In addition to those, there are some filters (whitelists, blacklists) to fine tune which tests get run.  For example, some boards are not supported in old stable kernel branches so they'll typically blacklist those to only run tests on newer kernels.

## How to add a device type

Each device type has an entry in the `device_types` dictionary.  Here's an example:

```yaml
  beagle_xm:
    name: 'beagle-xm'
    mach: omap2
    class: arm-dtb
    boot_method: uboot
    dtb: 'omap3-beagle-xm.dtb'
    filters:
      - blacklist: *allmodconfig_filter
      - blacklist: {kernel: ['v3.14']}
```
The various options are:
* `name` needs to match what LAVA labs use to identify a device type
* `mach` is to define a family of SoCs, originally from the arm board file names
* `arch` can be used instead of `class`
* `class` is used here define a particular class of devices such as `arm-dtb` or `arm64-dtb`
   In this example, the class is architecture-specific so it also defines the `arch` value.

## How to add a test plan
_To Do_
Add an entry in the `test_plans` dictionary.

## How to add a test configuration
_To Do_
Add an entry in the `test_configurations` dictionary.