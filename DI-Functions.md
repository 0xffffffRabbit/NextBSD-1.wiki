##Device Independent Functions

`int iflib_device_detach(device_t dev)`

Drivers should use this function for the parent bus' device_detach.

`int iflib_device_suspend(device_t dev)`

Drivers should use this function for the parent bus' device_suspend.

`int iflib_device_resume(device_t dev)`

Drivers should use this function for the parent bus' device_resume.

`int iflib_register(device_t dev, driver_t *driver, uint8_t addr[ETH_ADDR_LEN])`

Register the driver with iflib, initializing the shared context with the functions from _driver_ 
and registering the hardware address with the system.

`int iflib_queues_alloc(if_shared_ctx_t ctx, int txq_size, int rxq_size)`

Allocate the hardware transmit and receive queues of sizes _txq_size_ and _rxq_size_.

`int iflib_tx_structures_setup(if_shared_ctx_t sctx)`

Tell DI layer to set up its tx structures.

`void iflib_tx_structures_free(if_shared_ctx_t sctx)`

Tell DI layer to free its tx structures.

`int iflib_rx_structures_setup(if_shared_ctx_t sctx)`

Tell DI layer to set up its rx structures.

`void iflib_rx_structures_free(if_shared_ctx_t sctx)`

Tell DI layer to free its rx structures.

`void iflib_txq_addr_get(if_shared_ctx_t, int idx, uint64_t addrs[2])`

Get the virtual and physical address of hardware transmit queue _idx_. 
_addrs[0]_ is the virtual address and _addrs[1]_ is the physical address.

`void iflib_rxq_addr_get(if_shared_ctx_t, int idx, uint64_t addrs[2])`

Get the virtual and physical address of hardware receive queue _idx_. 
_addrs[0]_ is the virtual address and _addrs[1]_ is the physical address.

`int iflib_irq_alloc(if_shared_ctx_t sctx, if_irq_t irq_info, int rid, driver_filter_t filter, 
driver_intr_t handler, void *arg, char *name)`

For legacy interrupt use. Allocate an interrupt and install a handler that doesn't transparently 
make use of the DI layer. (in other words it calls the DI layer explicitly)

`int iflib_irq_alloc_generic(if_shared_ctx_t ctx, if_irq_t irq, int rid,
	intr_type_t type, driver_filter_t *filter, int qid, char *name)`

Allocate an interrupt of type _type_ \[IFLIB_INTR_TX, IFLIB_INTR_RX, IFLIB_INTR_LINK\] (making transparent use of the DI layer for tx and rx). Note that drivers with dedicated tx interrupts are expected to install
a filter that simply calculates the number of descriptors that are now available (credits).

`int iflib_legacy_setup(if_shared_ctx_t sctx, driver_filter_t filter, int *rid)`

Tell the DI layer to initialize for legacy (non-MSIX) interrupt handling.

`void iflib_led_create(if_shared_ctx_t sctx)`

Tell iflib to initialize the led device. The led func must be provided by the driver.

`void iflib_init(if_shared_ctx_t sctx)`

Serialized reset of the running driver. 

`void iflib_tx_intr_deferred(if_shared_ctx_t sctx, int txqid)`

Free transmitted buffers and transmit any enqueued packets on queue _txqid_.
Only needed for legacy fast irq handlers.

`void iflib_rx_intr_deferred(if_shared_ctx_t sctx, int rxqid)`

Process received packets and refill receive queue _rxqid_. 
Only needed for legacy drivers with a single interrupt.

`void iflib_link_intr_deferred(if_shared_ctx_t sctx)`

Tell the DI layer to handle a link interrupt.

`void iflib_link_state_change(if_shared_ctx_t sctx, uint64_t baudrate, int linkstate)`

Notify the DI layer that the link state has changed.

`int iflib_tx_cidx_get(if_shared_ctx_t sctx, int idx)`

Returns the current consumer index (next descriptor to be cleaned) of transmit queue _idx_.

`void iflib_tx_credits_update(if_shared_ctx_t sctx, int qid, int credits)`

Notify iflib that _credits_ more descriptors in transmit queue _idx_ are available.

`void iflib_stats_update(if_shared_ctx_t sctx)`

Update the system's statistics across all transmit and receive queues.

`void iflib_add_int_delay_sysctl(if_shared_ctx_t sctx, const char *, const char *,
			if_int_delay_info_t, int, int)`