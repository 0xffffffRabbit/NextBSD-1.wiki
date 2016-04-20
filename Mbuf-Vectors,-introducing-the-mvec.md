The mbuf vector is a new data structure that maximizes the density of references to segments by not storing fields of a given type at fixed offsets. Offsets are calculated at runtime in an mvec_toc when field accesses are done.


    #include <sys/mvec.h>

    struct mbuf *mvec_deserialize(struct mbuf *m, caddr_t scratch, int scratch_size)
  
Convert an mbuf chain to an mvec using roughly 32 bytes of scratch per element in the chain to avoid touching the elements in the chain more than once.

    struct mbuf *mvec_serialize(struct mbuf *);

Convert a chain of one or more mvecs to a legacy mbuf chain.

    struct mbuf *mvec_alloc(int how, int flags, int size);

Allocate an mbuf vector with capacity of _size_ using 4k/2k clusters.

    void mvec_unpack(struct mbuf *m, mvec_toc_t toc);

Populate the mbuf vector TOC (table of contents) with pointers to fields in the mbuf vector. 

    caddr_t mvec_datap(struct mvec_toc *toc, int off, int *avail);

Return a pointer to offset _off_ within an mbuf vector. The pointer _*avail_ contains the number of virtually contiguous bytes remaining at that address.

    caddr_t mvec_datap_idx(struct mvec_toc *toc, int idx, int off, int *avail);

Return a pointer to offset _off_ of the segment corresponding to _idx_ in an mbuf vector. The pointer _*avail_ contains the number of virtually contiguous bytes remaining at that address. This is currently the best way of iterating through all the segments in an mbuf vector.

    struct mbuf *mvec_defrag(struct mbuf *m, int how)

Allocate an mvec populated with the minimum number of 4k/2k clusters and then copy the contents of _m_ to it.



The mvec header is placed at the beginning of the mbuf data area and provides all the information needed for mvec_unpack to calculate the offsets of all the fields.

    typedef struct mvec_hdr {
	  /* offset value should be ignored if count is zero */
	  uint8_t	mh_ncl; 		/* number of distinct clusters */
	  uint8_t mh_ncliref;		/* number of clusters with internal references*/
	  uint8_t	mh_nmdata;      /* number of data segments (mbufs) */
	  uint8_t	mh_mdata_off;	/* offset of mbuf pointer array 
                                 * - followed by flags/type array 
                                 */
	  uint8_t mh_ndataptr;		/* number of data pointers (malloc) */
	  uint8_t	mh_nsegs;       /* number of total segments */

	  uint16_t mh_cl_off;		/* offset of m_cl array */

	  uint16_t mh_segoff;		/* offset of m_seg array - followed by type/index array */
	  uint16_t mh_mvec_size;		/* size of the mvec cluster */
	  uint32_t mh_pad[MV_PAD];
          void	(*mh_ext_free)	/* free routine if not the usual */
			(struct mbuf *, void *, void *);
    } *mvec_hdr_t;


The offsets are in increments of 8 bytes.


    typedef struct mvec_toc {
	  mvec_hdr_t mt_mh;
	  uint32_t *mt_iref;
	  m_clref_t mt_cl;
	  caddr_t *mt_mdata;
	  m_meta_t mt_mflags;
	  caddr_t *mt_dataptr;
	  m_seg_t mt_segs;
	  m_segmap_ent_t mt_segmap;
    } *mvec_toc_t;
    
The TOC points to each of the possible fields: 
* _mt_mh_ points to the mvec_hdr at the start of the vector.
* _mt_iref_ is an array of cluster refence counts. _mt_iref[0]_ is the reference count of the mvec itself. It is decremented each time an individual cluster's reference count goes to zero.
* _mt_cl_ points to an array of struct m_clref used to manage cluster references.
* _mt_mdata_ points to an array of struct *mbuf.
* _mt_mflags_ points to an array of mbuf flags.
* _mt_dataptr_ points to an array of data pointers. Not currently used, but it is intended for fast, efficient support of software segmentation offload for fast UDP segmentation or NICs that do not support TSO. The data pointer would point to a contiguous page that would hold copies of the packet headers.
* _mt_segs_ points to an array of offset / length pairs.
* _mt_segmap_ points to an array of segment map entries. The index in the array corresponds to the place of that segment in the packet. The fields are as follows:


        typedef struct m_segmap_ent {
                  uint16_t mse_type  : 3,
                           mse_eop : 1,
                           mse_index : 12;
        } *m_segmap_ent_t;

  * _mse_type_: one of _MVEC_TYPE_EMPTY_, _MVEC_TYPE_CLUSTER_, _MVEC_TYPE_MBUF_, and _MVEC_TYPE_DATA_.
  * _mse_eop_: End Of Packet. Applicable only to SW segmentation offload.
  * _mse_index_: The index in to the array of the corresponding type.





##Usage:


[_bus_dmamap_load_mvec_sg](https://github.com/NextBSD/NextBSD/blob/HEAD_MERGE/iflib-mvec/sys/kern/subr_bus_dma.c#L138)

[mvec_copy](https://github.com/NextBSD/NextBSD/blob/HEAD_MERGE/iflib-mvec/sys/kern/uipc_mvec.c#L895)
