There are, in effect, three parts to the iflib interface:

- The two parts to sub-classing the if_shared_context providing device dependent logic:
   - Critical path packet transmit and receive exported through function pointers in the if_shared_context
   - Slower configuration functions that use the kobj interface in the if_shared_context.

- The device independent logic in iflib provided to manage device independent state for the driver