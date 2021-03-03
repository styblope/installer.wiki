The [patch](https://github.com/styblope/installer/tree/release-4.7-rp) implements basic support for OpenShift deployment in non-default [vSphere resource pools](https://docs.vmware.com/en/VMware-vSphere/6.5/com.vmware.vsphere.resmgmt.doc/GUID-60077B40-66FF-4625-934A-641703ED7601.html) using IPI installation method. The current official installer only supports installation into the default resource pool which is a major obstacle for many customer use-cases such as multi-tenant vSphere operation. The issue has already been raised by other users but official solution hasn't yet been outlined:

https://bugzilla.redhat.com/show_bug.cgi?id=1852545  
https://github.com/openshift/installer/issues/3921

The provided patch is an outcome of an actual customer PoC and as such it has been tested in production vSphere environment. The modification introduces new `platform.vsphere.resourcePool` configuration parameter in `install-config.yaml` which defines the non-default resource pool under which OpenShift should be installed. The target resource pool must already exist in vSphere prior to the installation. The value is relative to the default resource pool path (i.e. it is appended to the default resource pool path)

| Parameter| Description | Values |
| ---      | ---         | ---    |
| `platform.vsphere.resourcePool` | The pool name relative to the default resource pool path. The value can include nested pools in the form `<parent pool>/<child pool>` | String |

The new parameter is applied to the following components:
- OVA template upload (govc api)
- master nodes (Terraform)
- worker nodes (MachineSets)

**Note:** At this point, the parameter is mandatory, so if you want to install to the default resource pool use the original OpenShift installer.

The patch is based on [4.7 release branch](https://github.com/openshift/installer/tree/release-4.7) 

The modifications to the upstream 4.7 release can be seen [here](https://github.com/openshift/installer/compare/release-4.7...styblope:release-4.7-rp)

## Building the patched installer
Clone the patch repo
```sh
git clone --single-branch -b release-4.7-rp https://github.com/styblope/installer.git
```

Apply the correct release image in the build rather than post-release by replace the `defaultReleaseImageOriginal` value in `pkg/asset/releaseimage/default.go` with `quay.io/openshift-release-dev/ocp-release@sha256:d74b1cfa81f8c9cc23336aee72d8ae9c9905e62c4874b071317a078c316f8a70`

Build the binary
```sh
./hack/build.sh
```

The compiled binary can be found in `bin/openshift-install`. I suggest to symlink/copy it to your OpenShift installation directory and rename it so that it doesn't conflict with the original release binary.

## TODO
- further improvements
  * CLI wizard and pool discovery
  * make the parameter optional
  * value validation
  * go tests
  * UPI support
  * add documentation
- see if this can be proposed as PR to the upstream