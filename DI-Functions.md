##Device Independent Functions

`int iflib_device_attach(device_t dev)`

Newbus drivers should use this function in lieu of their own device_attach.

`int iflib_device_detach(device_t dev)`

Newbus drivers should use this function for the parent bus' device_detach.

`int iflib_device_suspend(device_t dev)`

Drivers should use this function for the parent bus' device_suspend.

`int iflib_device_resume(device_t dev)`

Drivers should use this function for the parent bus' device_resume.

`int iflib_device_register(device_t dev, void *softc, if_shared_ctx_t sctx, if_ctx_t *ctxp)`

Non newbus drivers should call register for invoking the attach logic.

`int iflib_device_deregister(if_ctx_t);`

Non newbus drivers should call deregister for invoking the detach logic.

`int iflib_irq_alloc(if_shared_ctx_t sctx, if_irq_t irq_info, int rid, driver_filter_t filter, 
driver_intr_t handler, void *arg, char *name)`

For legacy interrupt use. Allocate an interrupt and install a handler that doesn't transparently 
make use of the DI layer. (in other words it calls the DI layer explicitly)

`int iflib_irq_alloc_generic(if_shared_ctx_t ctx, if_irq_t irq, int rid,
	intr_type_t type, driver_filter_t *filter, int qid, char *name)`

Allocate an interrupt of type _type_ \[IFLIB_INTR_TX, IFLIB_INTR_RX, IFLIB_INTR_LINK\] (making transparent use of the DI layer for tx and rx). Note that drivers with dedicated tx interrupts are expected to install
a filter that simply calculates the number of descriptors that are now available (credits).

`void iflib_led_create(if_shared_ctx_t sctx)`

Tell iflib to initialize the led device. The led func must be provided by the driver.

`void iflib_tx_intr_deferred(if_shared_ctx_t sctx, int txqid)`

Free transmitted buffers and transmit any enqueued packets on queue _txqid_.
Only needed for legacy fast irq handlers.

`void iflib_rx_intr_deferred(if_shared_ctx_t sctx, int rxqid)`

Process received packets and refill receive queue _rxqid_. 
Only needed for legacy drivers with a single interrupt.

`void iflib_link_intr_deferred(if_ctx_t ctx)`

Tell the DI layer to handle a link interrupt.

`void iflib_link_state_change(if_ctx_t sctx, int linkstate)`

Notify the DI layer that the link state has changed.

`void iflib_led_create(if_ctx_t ctx)`

`void iflib_add_int_delay_sysctl(if_ctx_t ctx, const char *, const char *,
			if_int_delay_info_t, int, int)`