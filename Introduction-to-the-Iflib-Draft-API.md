There are, in effect, three parts to the iflib interface:

- The two parts to sub-classing the if_shared_context providing device dependent logic:
   - Critical path packet handling
   - Slower configuration functions

- The device independent logic in iflib provided to manage device independent state for the driver