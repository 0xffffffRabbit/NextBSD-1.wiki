##Device Dependent Configuration Functions

`int ifdi_detach(if_shared_ctx_t sctx)`

`void ifdi_init(if_shared_ctx_t sctx)`

`void ifdi_stop(if_shared_ctx_t sctx)`

`void ifdi_intr_enable(if_shared_ctx_t sctx)`

`void ifdi_intr_disable(if_shared_ctx_t sctx)`

`void	ifdi_multi_set(if_shared_ctx_t sctx)`

`int	ifdi_queues_alloc(if_shared_ctx_t sctx)`

`void	ifdi_update_link_status(if_shared_ctx_t sctx)`

`int  ifdi_mtu_set(if_shared_ctx_t sctx, uint32_t mtu)`

`void ifdi_media_status(if_shared_ctx_t sctx, struct ifmediareq *ifr)`

`int  ifdi_media_change(if_shared_ctx_t sctx)`

`void	ifdi_promisc_config(if_shared_ctx_t sctx, int)`

`void ifdi_tx_structures_free(if_shared_ctx_t sctx)`

`void ifdi_rx_structures_free(if_shared_ctx_t sctx)`

###Optional functions:

`int ifdi_suspend(if_shared_ctx_t sctx)`

`int ifdi_resume(if_shared_ctx_t sctx)`

`void ifdi_tx_intr_enable(if_shared_ctx_t sctx, int qid)`

`void ifdi_rx_intr_enable(if_shared_ctx_t sctx, int qid)`

`void ifdi_link_intr_enable(if_shared_ctx_t sctx, int qid)`

`void ifdi_timer(if_shared_ctx_t sctx)`

`void ifdi_media_set(if_shared_ctx_t sctx)`

`void	ifdi_vlan_register(if_shared_ctx_t sctx, uint16_t vtag)`

`void	ifdi_vlan_unregister(if_shared_ctx_t sctx, uint16_t vtag)`

`int	ifdi_txq_setup(if_shared_ctx_t sctx, int qid)`

`int	ifdi_rxq_setup(if_shared_ctx_t sctx, int qid)`

`void ifdi_watchdog_reset(if_shared_ctx_t sctx)`

`void ifdi_led_func(if_shared_ctx_t sctx, int onoff)`

`int		ifdi_sysctl_int_delay(if_shared_ctx_t sctx, if_int_delay_info_t iidi)`

`int ifdi_i2c_req(if_shared_ctx_t sctx, struct ifi2creq *req)`