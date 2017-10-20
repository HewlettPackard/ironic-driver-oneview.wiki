# Known bugs

## OpenStack Newton

### agent_pxe_oneview does not work

OneView does not allow changing a Server Profile applied to a powered on Server Hardware. As boot device order is managed at the Server Profile, one cannot change such order on powered on servers. agent_pxe_oneview overrides Ironic's base agent driver implementation to force a power off before changing the boot device order during deployment relying on a specific interface with vendor specific code. At the end of the development cycle, such mechanism was removed in favor of a more maintainable mechanism using mixin code at the agent interface code, but OneView version of this did not make into this version. The following patch fix this.

Link to patch code:

Instructions:
* download stable/newton Ironic code: 
  * `git clone -b stable/newton git://git.openstack.org/openstack/ironic`
* apply the newton_01.diff patch:
  * `git apply ../a235377.diff`
* install patched ironic: 
  * `python setup.py install`
* restart conductor service: 
  * `service ironic-conductor restart`

Last tested on stable/newton code at commit: [58a41817fde4088cbf4a51991ed71663f86348fb](https://git.openstack.org/cgit/openstack/ironic/commit/?h=stable/newton&id=58a41817fde4088cbf4a51991ed71663f86348fb)

First detected [here](https://bugs.launchpad.net/ironic/+bug/1503855).

Attempt to submit code to Ironic: https://review.openstack.org/#/c/397846/