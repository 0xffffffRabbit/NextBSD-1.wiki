#Device Dependent Configuration Functions
**Routines registered with iflib by the driver.**

## Soft queue setup and teardown
###Mandatory
`int ifdi_queues_alloc(if_ctx_t ctx, caddr_t *vaddrs, uint64_t *paddrs, int nqs)`

_ifdi_queues_alloc_ is called during the iflib attach. _vaddrs_ and _paddrs_ are arrays of 
virtual and physical addresses respectively of the hardware transmit and receive queues, and 
if relevant, any command completion queues. _nqs_ is the number of queues per qset. For a driver
with one receive queue and one transmit queue _nqs_ would equal 2. The driver is expected to allocate
any soft queues that it needs and make note of the hardware queues.

`void ifdi_queues_free(if_ctx_t ctx)`

In its implementation of _ifdi_queues_free_ the driver is expected to free its soft queues.

###Optional
`int	ifdi_txq_setup(if_ctx_t ctx, uint16_t qid)`

Optional function to run for each transmit queue when iflib is initializing queues.

`int	ifdi_rxq_setup(if_ctx_t ctx, uint16_t qid)`

Optional function to run for each receive queue when iflib is initializing queues.

##Device setup and teardown 
###Mandatory

`int ifdi_attach_pre(if_ctx_t ctx)`

In its implementation of _ifdi_attach_pre_ the driver is expect to perform any attach logic
that precedes interrupt and queue allocation, queue setup, and interrupt assignment.

`int ifdi_attach_post(if_ctx_t ctx)`

In its implementation of _ifdi_attach_post_ the driver is expect to perform any attach logic
that follows interrupt and queue allocation, queue setup, and interrupt assignment.

`int ifdi_detach(if_ctx_t ctx)`

Free any resources allocated by the driver in _ifdi_attach_pre_ and _ifdi_attach_post_.

###Optional
`void	ifdi_vlan_register(if_ctx_t ctx, uint16_t vtag)`

_ifdi_vlan_register is called by the VLAN config eventhandler. _vtag_ is the new VLAN tag.

`void	ifdi_vlan_unregister(if_ctx_t ctx, uint16_t vtag)`

_ifdi_vlan_register is called by the VLAN unconfig eventhandler. _vtag_ is the VLAN tag.

`int ifdi_suspend(if_ctx_t ctx)`

`int ifdi_resume(if_ctx_t ctx)`

##Device configuration
Status change handlers.

`void ifdi_init(if_ctx_t ctx)`

_ifdi_init_ will initialize and bring up the hardware, e.g., reset the chip
and enable the receiver unit.  It should mark the interface running, but
not active (IFF_DRV_RUNNING, ~IIF_DRV_OACTIVE).

`void ifdi_stop(if_ctx_t ctx)`

_ifdi_stop_ should disable all traffic on the interface.

`void ifdi_multi_set(if_ctx_t ctx)`

_ifdi_multi_set_ should program the interfaces multicast addresses.

`int  ifdi_mtu_set(if_ctx_t ctx, uint32_t mtu)`

_ifdi_mtu_set_ should set the interfaces mtu to _mtu_.

`void ifdi_media_status(if_ctx_t ctx, struct ifmediareq *ifr)`

In _ifdi_media_status_ the driver is expected to set the link type and speed in
ifmr->ifm_active.

`int  ifdi_media_change(if_ctx_t ctx)`

_ifdi_media_change_ is called when the user changes speed/duplex using the media/mediaopt 
option with ifconfig.

`void ifdi_promisc_set(if_ctx_t ctx, int flags)`

_ifdi_promisc_set_ is called when the interface flags are set for the interface. _flags_ contains
the interfaces' ifnet flags.

`uint64_t ifdi_get_counter(if_ctx_t ctx, ift_counter cnt)`

_ifdi_get_counter_ returns the value for counter _cnt_.

`void ifdi_update_admin_status(if_ctx_t ctx)`


###Optional
`void ifdi_media_set(if_ctx_t ctx)`


##Interrupt enable / disable
###Mandatory
`void ifdi_intr_enable(if_ctx_t ctx)`

Enable all interrupts.

`void ifdi_queue_intr_enable(if_ctx_t ctx, uint16_t qid)`

Enable interrupts on queue _qid_.

`void ifdi_intr_disable(if_ctx_t ctx)`

Disable all interrupts.

###IOV Support

`int iov_init(if_ctx_t, uint16_t num_vfs, const nvlist_t *params)`

Initialize _num_vfs_ VFs.

`void iov_uninit(if_ctx_t ctx)`

Tear down the context for all VFs.

`void ifdi_vflr_handle(if_ctx_t ctx)`

Handle any VFs that have reset themselves via a Function Level Reset(FLR).

`int ifdi_vf_add(if_ctx_t ctx, uint16_t vfnum, const nvlist_t *params)`

Set parameters in _params_ in VF _vfnum_.

###Optional

`void ifdi_link_intr_enable(if_ctx_t ctx)`

##Service Routines
###Optional
`void ifdi_timer(if_ctx_t ctx)`

Optional timer routine that will be run every 500ms.

`void ifdi_watchdog_reset(if_ctx_t ctx)`

Optional function to run when a transmit queue is hung.

##Other functions

`void ifdi_led_func(if_ctx_t ctx, int onoff)`

`int ifdi_sysctl_int_delay(if_ctx_t ctx, if_int_delay_info_t iidi)`
 
`int ifdi_i2c_req(if_ctx_t ctx, struct ifi2creq *req)`