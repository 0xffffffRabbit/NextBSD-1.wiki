
`int ifdi_detach(if_shared_ctx_t sctx)`

`int ifdi_suspend(if_shared_ctx_t sctx)`

`int ifdi_resume(if_shared_ctx_t sctx)`

`void ifdi_init(if_shared_ctx_t sctx)`

`void ifdi_stop(if_shared_ctx_t sctx)`

`void ifdi_intr_enable(if_shared_ctx_t sctx)`

`void ifdi_intr_disable(if_shared_ctx_t sctx)`

`void ifdi_tx_intr_enable(if_shared_ctx_t sctx, int qid)`

`void ifdi_rx_intr_enable(if_shared_ctx_t sctx, int qid)`

`void em_if_link_intr_enable(if_shared_ctx_t sctx, int qid)`