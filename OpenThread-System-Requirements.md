## Minimal Thread device

| Functionality (for cortex-m3 target) | Minimum Requirements               |
|--------------------------------------|------------------------------------|
| OpenThread core                      | 67 KB of code, 14 KB RAM           |
| AES and SHA-256 (using mbedtls)      | 15 KB of code, 800 bytes RAM       |
| **Total:**                           | 82 KB disk space, 17 KB RAM        |

## Full Thread device

| Functionality (for cortex-m3 target) | Minimum Requirements               |
|--------------------------------------|------------------------------------|
| OpenThread core                      | 97 KB of code, XX KB RAM           |
| AES and SHA-256 (using mbedtls)      | 15 KB of code, XX KB RAM           |
| **Total:**                           | 112 KB disk space, XX KB RAM        |

Note: number do not include Thread Commissioning, which requires non-trivial resources.

Given that the IEEE 802.15.4-2006 2.4 GHz data rate is relatively low, the computational requirements for Thread are modest. Typically, any device capable of supporting the computational requirements of ZigBee can support the computational requirements of OpenThread.  After all, Thread was designed to support existing IEEE 802.15.4 hardware.

```
 libopenthread-mtd.a 
   text	   data	    bss	    dec	    hex	filename
   3042	      0	   9836	  12878	   324e	libopenthread_mtd_a-openthread.o (ex libopenthread-mtd.a)
     90	      0	      0	     90	     5a	libopenthread_mtd_a-coap_base.o (ex libopenthread-mtd.a)
   1934	      0	      0	   1934	    78e	libopenthread_mtd_a-coap_client.o (ex libopenthread-mtd.a)
   1178	      0	      0	   1178	    49a	libopenthread_mtd_a-coap_header.o (ex libopenthread-mtd.a)
    420	      0	      0	    420	    1a4	libopenthread_mtd_a-coap_server.o (ex libopenthread-mtd.a)
     58	      0	      0	     58	     3a	libopenthread_mtd_a-crc16.o (ex libopenthread-mtd.a)
   2275	      0	      0	   2275	    8e3	libopenthread_mtd_a-logging.o (ex libopenthread-mtd.a)
   2568	      0	      0	   2568	    a08	libopenthread_mtd_a-message.o (ex libopenthread-mtd.a)
    168	      0	      0	    168	     a8	libopenthread_mtd_a-tasklet.o (ex libopenthread-mtd.a)
    330	      0	      0	    330	    14a	libopenthread_mtd_a-timer.o (ex libopenthread-mtd.a)
    272	      0	      0	    272	    110	libopenthread_mtd_a-tlvs.o (ex libopenthread-mtd.a)
    422	      0	      0	    422	    1a6	libopenthread_mtd_a-trickle_timer.o (ex libopenthread-mtd.a)
    866	      0	      0	    866	    362	libopenthread_mtd_a-aes_ccm.o (ex libopenthread-mtd.a)
     36	      0	      0	     36	     24	libopenthread_mtd_a-aes_ecb.o (ex libopenthread-mtd.a)
     64	      0	      0	     64	     40	libopenthread_mtd_a-hmac_sha256.o (ex libopenthread-mtd.a)
    186	      0	      0	    186	     ba	libopenthread_mtd_a-openthread-crypto.o (ex libopenthread-mtd.a)
     16	      0	      0	     16	     10	libopenthread_mtd_a-mbedtls.o (ex libopenthread-mtd.a)
     42	      0	      0	     42	     2a	libopenthread_mtd_a-sha256.o (ex libopenthread-mtd.a)
   5069	      0	      0	   5069	   13cd	libopenthread_mtd_a-mac.o (ex libopenthread-mtd.a)
   1706	      0	      0	   1706	    6aa	libopenthread_mtd_a-mac_frame.o (ex libopenthread-mtd.a)
   1752	      0	      0	   1752	    6d8	libopenthread_mtd_a-dataset.o (ex libopenthread-mtd.a)
   4044	      0	      0	   4044	    fcc	libopenthread_mtd_a-dataset_manager.o (ex libopenthread-mtd.a)
    126	      0	      0	    126	     7e	libopenthread_mtd_a-timestamp.o (ex libopenthread-mtd.a)
    876	      0	      0	    876	    36c	libopenthread_mtd_a-icmp6.o (ex libopenthread-mtd.a)
   3382	      0	      0	   3382	    d36	libopenthread_mtd_a-ip6.o (ex libopenthread-mtd.a)
    948	      0	      0	    948	    3b4	libopenthread_mtd_a-ip6_address.o (ex libopenthread-mtd.a)
    234	      0	      0	    234	     ea	libopenthread_mtd_a-ip6_filter.o (ex libopenthread-mtd.a)
   1098	      0	      0	   1098	    44a	libopenthread_mtd_a-ip6_mpl.o (ex libopenthread-mtd.a)
    194	      0	      0	    194	     c2	libopenthread_mtd_a-ip6_routes.o (ex libopenthread-mtd.a)
   1112	      0	      0	   1112	    458	libopenthread_mtd_a-netif.o (ex libopenthread-mtd.a)
    736	      0	      0	    736	    2e0	libopenthread_mtd_a-udp6.o (ex libopenthread-mtd.a)
    427	      0	      0	    427	    1ab	libopenthread_mtd_a-announce_begin_server.o (ex libopenthread-mtd.a)
    854	      0	      0	    854	    356	libopenthread_mtd_a-energy_scan_server.o (ex libopenthread-mtd.a)
    676	      0	      0	    676	    2a4	libopenthread_mtd_a-key_manager.o (ex libopenthread-mtd.a)
    588	      0	      0	    588	    24c	libopenthread_mtd_a-link_quality.o (ex libopenthread-mtd.a)
   3708	      0	      0	   3708	    e7c	libopenthread_mtd_a-lowpan.o (ex libopenthread-mtd.a)
   6344	      0	      0	   6344	   18c8	libopenthread_mtd_a-mesh_forwarder.o (ex libopenthread-mtd.a)
  11534	      0	      0	  11534	   2d0e	libopenthread_mtd_a-mle.o (ex libopenthread-mtd.a)
   1929	      0	      0	   1929	    789	libopenthread_mtd_a-network_data.o (ex libopenthread-mtd.a)
   1132	      0	      0	   1132	    46c	libopenthread_mtd_a-network_data_leader.o (ex libopenthread-mtd.a)
    598	      0	      0	    598	    256	libopenthread_mtd_a-panid_query_server.o (ex libopenthread-mtd.a)
   1874	      0	      0	   1874	    752	libopenthread_mtd_a-network_diagnostic.o (ex libopenthread-mtd.a)
    498	      0	      0	    498	    1f2	libopenthread_mtd_a-thread_netif.o (ex libopenthread-mtd.a)
    528	      0	      0	    528	    210	libopenthread_mtd_a-slaac_address.o (ex libopenthread-mtd.a)
    200	      0	      0	    200	     c8	libopenthread_mtd_a-mac_blacklist.o (ex libopenthread-mtd.a)
    316	      0	      0	    316	    13c	libopenthread_mtd_a-mac_whitelist.o (ex libopenthread-mtd.a)

libmbedcrypto.a 
   text	   data	    bss	    dec	    hex	filename
     22	      0	      0	     22	     16	libmbedcrypto_a-hardware_entropy.o (ex libmbedcrypto.a)
  11348	      0	      0	  11348	   2c54	libmbedcrypto_a-aes.o (ex libmbedcrypto.a)
    908	      0	      0	    908	    38c	libmbedcrypto_a-md.o (ex libmbedcrypto.a)
    202	      0	      0	    202	     ca	libmbedcrypto_a-md_wrap.o (ex libmbedcrypto.a)
    732	      0	     20	    752	    2f0	libmbedcrypto_a-memory_buffer_alloc.o (ex libmbedcrypto.a)
     26	      8	      0	     34	     22	libmbedcrypto_a-platform.o (ex libmbedcrypto.a)
   1272	      0	      0	   1272	    4f8	libmbedcrypto_a-sha256.o (ex libmbedcrypto.a)
```