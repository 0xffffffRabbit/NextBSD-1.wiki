##Device Independent Functions

`int iflib_device_detach(device_t)`

`int iflib_device_suspend(device_t)`

`int iflib_device_resume(device_t)`

`int iflib_register(device_t dev, driver_t *driver, uint8_t addr[ETH_ADDR_LEN])`

`int iflib_queues_alloc(if_shared_ctx_t ctx, int txq_size, int rxq_size)`

`int iflib_tx_structures_setup(if_shared_ctx_t)`

`void iflib_tx_structures_free(if_shared_ctx_t)`

`int iflib_rx_structures_setup(if_shared_ctx_t)`

`void iflib_rx_structures_free(if_shared_ctx_t)`

`void iflib_txq_addr_get(if_shared_ctx_t, int idx, uint64_t addrs[2])`

`void iflib_rxq_addr_get(if_shared_ctx_t, int idx, uint64_t addrs[2])`

`int iflib_irq_alloc(if_shared_ctx_t, if_irq_t, int, driver_filter_t, driver_intr_t, void *arg, char *name)`

`int iflib_irq_alloc_generic(if_shared_ctx_t ctx, if_irq_t irq, int rid,
							intr_type_t type, driver_filter_t *filter, int qid, char *name)`

`int iflib_legacy_setup(if_shared_ctx_t, driver_filter_t, int *)`

`void iflib_led_create(if_shared_ctx_t)`

`void iflib_init(if_shared_ctx_t)`

`void iflib_legacy_intr_deferred(if_shared_ctx_t)`

`void iflib_link_intr_deferred(if_shared_ctx_t)`

`void iflib_link_state_change(if_shared_ctx_t, uint64_t, int)`

`int iflib_tx_cidx_get(if_shared_ctx_t, int)`

`void iflib_tx_credits_update(if_shared_ctx_t, int, int)`

`void iflib_stats_update(if_shared_ctx_t)`

`void iflib_add_int_delay_sysctl(if_shared_ctx_t, const char *, const char *,
								if_int_delay_info_t, int, int)`