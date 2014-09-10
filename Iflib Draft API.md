There are, in effect, three parts to the iflib interface:

- The two parts to sub-classing the if_shared_context providing device dependent logic:
   - Critical path packet handling
   - Slower configuration functions

- The device independent logic in iflib provided to manage device independent state for the driver

# Iflib layer

### iflib_setprop(...)
Callback for setting a driver property.

### iflib_getprop(...)
Callback for fetching a driver property.

### iflib_tx(bus_dma_segment_t *segs, int nsegs, void *ctx)
Marshal one packet on to the hardware ring corresponding to ctx.

### iflib_tx_flush(void *ctx)
Perform any delayed operations such as poking the doorbell register.

### iflib_rx(void *data, u_char type, void *ctx)
Pass one packet of data type 'type' to the iflib layer.

### iflib_rx_flush(void *ctx)
Inform the iflib layer there there are no more buffers pending in the hardware rx ring.
