#Overview of writing an iflib driver

### Ensuring that your driver is picked and iflib has the necessary values for initial configuration


Declare your PCI IDs and device strings:

    pci_vendor_info_t portal_vendor_info_array[] = 
    {
        PVID(MY_VENDOR_ID, MY_DEVICE_ID_1, "MegaCorp(R) Petabit v1 Network Driver"),
        PVID(MY_VENDOR_ID, MY_DEVICE_ID_2, "MegaCorp(R) Petabit v2 Network Driver"),
        PVID_END
     };


Add the newbus entry points. Note that for non-IOV drivers the only function you need to write is 
`_register(device_t dev)` which will be explained and implemented below.

    static device_method_t portal_methods[] = {
        /* Device interface */
        DEVMETHOD(device_register, portal_register),
        DEVMETHOD(device_probe, iflib_device_probe),
        DEVMETHOD(device_attach, iflib_device_attach),
        DEVMETHOD(device_detach, iflib_device_detach),
        DEVMETHOD(device_shutdown, iflib_device_shutdown),
        DEVMETHOD(device_suspend, iflib_device_suspend),
        DEVMETHOD(device_resume, iflib_device_resume),
    #ifdef PCI_IOV
        DEVMETHOD(pci_iov_init, portal_init_iov),
        DEVMETHOD(pci_iov_uninit, portal_uninit_iov),
        DEVMETHOD(pci_iov_add_vf, portal_add_vf),
    #endif /* PCI_IOV */
        DEVMETHOD_END
    };

Register your device methods as being part of a module that is a child of the PCI bus. Note that
this module depends on pci, ether, and iflib being in the kernel.

    static driver_t portal_driver = {
            "portal", portal_methods, sizeof(struct portal_softc),
    };

    devclass_t portal_devclass;
    DRIVER_MODULE(portal, pci, portal_driver, portal_devclass, 0, 0);

    MODULE_DEPEND(portal, pci, 1, 1, 1);
    MODULE_DEPEND(portal, ether, 1, 1, 1);
    MODULE_DEPEND(portal, iflib, 1, 1, 1);

Declare your iflib 'DD' device dependent configuration methods:

    static device_method_t portal_if_methods[] = {
        DEVMETHOD(ifdi_attach_pre, portal_if_attach_pre),
        DEVMETHOD(ifdi_attach_post, portal_if_attach_post),
        DEVMETHOD(ifdi_detach, portal_if_detach),
        DEVMETHOD(ifdi_shutdown, portal_if_shutdown),
        DEVMETHOD(ifdi_suspend, portal_if_suspend),
        DEVMETHOD(ifdi_resume, portal_if_resume),
        DEVMETHOD(ifdi_init, portal_if_init),
        DEVMETHOD(ifdi_stop, portal_if_stop),
        DEVMETHOD(ifdi_msix_intr_assign, portal_if_msix_intr_assign),
        DEVMETHOD(ifdi_intr_enable, portal_if_enable_intr),
        DEVMETHOD(ifdi_intr_disable, portal_if_disable_intr),
        DEVMETHOD(ifdi_queue_intr_enable, portal_if_queue_intr_enable),
        DEVMETHOD(ifdi_queues_alloc, portal_if_queues_alloc),
        DEVMETHOD(ifdi_queues_free, portal_if_queues_free),
        DEVMETHOD(ifdi_update_admin_status, portal_if_update_admin_status),
        DEVMETHOD(ifdi_multi_set, portal_if_multi_set),
        DEVMETHOD(ifdi_mtu_set, portal_if_mtu_set),
        DEVMETHOD(ifdi_crcstrip_set, portal_if_crcstrip_set),
        DEVMETHOD(ifdi_media_status, portal_if_media_status),
        DEVMETHOD(ifdi_media_change, portal_if_media_change),
        DEVMETHOD(ifdi_promisc_set, portal_if_promisc_set),
        DEVMETHOD(ifdi_timer, portal_if_timer),
        DEVMETHOD(ifdi_vlan_register, portal_if_vlan_register),
        DEVMETHOD(ifdi_vlan_unregister, portal_if_vlan_unregister),
        DEVMETHOD(ifdi_get_counter, portal_if_get_counter),
        DEVMETHOD_END
    };

    static driver_t portal_if_driver = {
       "portal_if", portal_if_methods, sizeof(struct portal_softc)
    };



Declare your _if_txrx_ structure which you initialize elsewhere to point to the packet handling functions.

    extern struct if_txrx portal1_txrx;


In your equivalent to portal_txrx.c you'll define the txrx functions legacy interrupt handler and initial
the txrx structure:

    /* In portal_txrx.c */
    struct if_txrx portal_txrx  = {
         portal_isc_txd_encap,
         portal_isc_txd_flush,
         portal_isc_txd_credits_update,
         portal_isc_rxd_available,
         portal_isc_rxd_pkt_get,
         portal_isc_rxd_refill,
         portal_isc_rxd_flush,
         portal_intr
    };


Declare and initialize the iflib shared context. It contains values for options that are constant across
all instance of this interface. Note that this is will be how we register the portal_if_methods and the txrx
methods with iflib below.

    static struct if_shared_ctx portal1_sctx_init = {
        .isc_magic = IFLIB_MAGIC,
        .isc_q_align = PAGE_SIZE,/* max(DBA_ALIGN, PAGE_SIZE) */
        .isc_tx_maxsize = PORTAL_TSO_SIZE,

        .isc_tx_maxsegsize = PAGE_SIZE*4,

        .isc_rx_maxsize = PAGE_SIZE*4,
        .isc_rx_nsegments = 1,
        .isc_rx_maxsegsize = PAGE_SIZE*4,
        .isc_ntxd = DEFAULT_TXD,
        .isc_nrxd = DEFAULT_RXD,
        .isc_nfl = 1,
        .isc_qsizes[0] = roundup2((DEFAULT_TXD * sizeof(union portal_tx_desc)) +
                                                          sizeof(u32), DBA_ALIGN),
        .isc_qsizes[1] = roundup2(DEFAULT_RXD *
                                                          sizeof(union portal_rx_desc), DBA_ALIGN),
        .isc_nqs = 2,

        .isc_admin_intrcnt = 1,
        .isc_vendor_info = portal_vendor_info_array,
        .isc_driver_version = portal_driver_version,
        .isc_txrx = &portal_txrx,
        .isc_driver = &portal_if_driver,
    };

    if_shared_ctx_t portal_sctx = &portal_sctx_init;

 
The `_register` function will do any runtime checks on settings passed in by way of kenv tunables and then
return the driver private shared context.

     static void *
     portal_register(device_t dev)
     {
       ...
       return (portal_sctx);
     }




