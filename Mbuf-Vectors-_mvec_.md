    #include <sys/mvec.h>

    struct mbuf *mvec_deserialize(struct mbuf *m, caddr_t scratch, int scratch_size)
  
Convert an mbuf chain to an mvec using roughly 32 bytes of scratch per element in the chain to avoid touching the elements in the chain more than once.

    struct mbuf *mvec_serialize(struct mbuf *);

Convert a chain of one or more mvecs


    struct mbuf *mvec_alloc(int how, int flags, int size);

    void mvec_unpack(struct mbuf *m, mvec_toc_t toc);

    caddr_t mvec_datap(struct mvec_toc *toc, int off, int *avail);

    caddr_t mvec_datap_idx(struct mvec_toc *toc, int idx, int off, int *avail);

    struct mbuf *mvec_defrag(struct mbuf *, int how)



    