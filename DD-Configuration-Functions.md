##Device Dependent Configuration Functions

`int ifdi_attach_pre(if_ctx_t ctx)`

`int ifdi_attach_post(if_ctx_t ctx)`

`int ifdi_detach(if_ctx_t ctx)`

`void ifdi_init(if_ctx_t ctx)`

`void ifdi_stop(if_ctx_t ctx)`

`void ifdi_intr_enable(if_ctx_t ctx)`

`void ifdi_intr_disable(if_ctx_t sctx)`

`void	ifdi_promisc_set(if_ctx_t ctx, int)`

`void	ifdi_multi_set(if_ctx_t ctx)`

`int  ifdi_mtu_set(if_ctx_t ctx, uint32_t mtu)`

`void ifdi_media_status(if_ctx_t ctx, struct ifmediareq *ifr)`

`int  ifdi_media_change(if_ctx_t ctx)`

`int ifdi_queues_alloc(if_ctx_t ctx)`

`void ifdi_qset_structures_free(if_ctx_t ctx)`

###Optional functions:

`int ifdi_suspend(if_ctx_t ctx)`

`int ifdi_resume(if_ctx_t ctx)`

`void ifdi_rx_intr_enable(if_ctx_t ctx, uint16_t qid)`

`void ifdi_link_intr_enable(if_ctx_t ctx)`

`void ifdi_timer(if_ctx_t ctx)`

`void ifdi_media_set(if_ctx_t ctx)`

`void	ifdi_vlan_register(if_ctx_t ctx, uint16_t vtag)`

`void	ifdi_vlan_unregister(if_ctx_t ctx, uint16_t vtag)`

`int	ifdi_txq_setup(if_ctx_t ctx, uint16_t qid)`

`int	ifdi_rxq_setup(if_ctx_t ctx, uint16_t qid)`

`void ifdi_watchdog_reset(if_ctx_t ctx)`

`void ifdi_led_func(if_ctx_t ctx, int onoff)`

`int		ifdi_sysctl_int_delay(if_ctx_t ctx, if_int_delay_info_t iidi)`

`int ifdi_i2c_req(if_ctx_t ctx, struct ifi2creq *req)`