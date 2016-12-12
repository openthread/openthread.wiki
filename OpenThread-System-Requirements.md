## Sleep end node

| Functionality (for cortex-m3 target) | Minimum Requirements               |
|--------------------------------------|------------------------------------|
| OpenThread core                      | 51 KB of code, 14 KB RAM           |
| OpenThread CLI                       | 5 KB of code, 2 KB RAM             |
| AES and SHA-256 (using mbedtls)      | 17 KB of code, 800 bytes RAM       |
| **Total:**                           | 73 KB disk space, 17 KB RAM        |

## Router

| Functionality (for cortex-m3 target) | Minimum Requirements               |
|--------------------------------------|------------------------------------|
| OpenThread core                      | XX KB of code, XX KB RAM           |
| OpenThread CLI                       | XX KB of code, XX KB RAM           |
| AES and SHA-256 (using mbedtls)      | XX KB of code, XX bytes RAM        |
| **Total:**                           | XX KB disk space, XX KB RAM        |

## Border router

| Functionality (for cortex-m3 target) | Minimum Requirements               |
|--------------------------------------|------------------------------------|
| OpenThread core                      | XX KB of code and XX KB of RAM     |
| OpenThread CLI                       | XX KB of code and XX KB of RAM     |
| AES and SHA-256 (using mbedtls)      | XX KB of code and XX bytes of RAM  |
| **Total:**                           | XX KB disk space, XX KB RAM        |


Notes:
- The resource requirements here are for Thread's router-capable device functionality.  Resource requirements can be significantly reduced for Thread end-device-only functionality (reduce message buffers, remove mle_router, address_resolver, and so on).
- These numbers do not include Thread Commissioning, which will require a non-trivial amount of resources.

Given that the IEEE 802.15.4-2006 2.4 GHz data rate is relatively low, the computational requirements for Thread are modest. Typically, any device capable of supporting the computational requirements of ZigBee can support the computational requirements of OpenThread.  After all, Thread was designed to support existing IEEE 802.15.4 hardware.

```
libopenthread.a
   text	   data	    bss	    dec	    hex	filename
   1452	      0	   5412	   6864	   1ad0	openthread.o (ex libopenthread.a)
    932	      0	      0	    932	    3a4	coap_header.o (ex libopenthread.a)
    242	      0	      0	    242	     f2	coap_server.o (ex libopenthread.a)
    538	      0	      0	    538	    21a	logging.o (ex libopenthread.a)
   1420	      0	   8208	   9628	   259c	message.o (ex libopenthread.a)
    160	      0	      8	    168	     a8	tasklet.o (ex libopenthread.a)
    312	      4	     20	    336	    150	timer.o (ex libopenthread.a)
    752	      0	      0	    752	    2f0	aes_ccm.o (ex libopenthread.a)
   3065	      4	     28	   3097	    c19	mac.o (ex libopenthread.a)
   1396	      0	      0	   1396	    574	mac_frame.o (ex libopenthread.a)
    254	      0	      0	    254	     fe	mac_whitelist.o (ex libopenthread.a)
    940	      2	      8	    950	    3b6	icmp6.o (ex libopenthread.a)
    788	      0	      0	    788	    314	ip6_address.o (ex libopenthread.a)
   1234	      4	    160	   1398	    576	ip6.o (ex libopenthread.a)
    276	      0	      0	    276	    114	ip6_mpl.o (ex libopenthread.a)
    200	      0	      4	    204	     cc	ip6_routes.o (ex libopenthread.a)
    906	      4	      4	    914	    392	netif.o (ex libopenthread.a)
    686	      2	      4	    692	    2b4	udp6.o (ex libopenthread.a)
   2639	      0	      0	   2639	    a4f	address_resolver.o (ex libopenthread.a)
    422	      0	      0	    422	    1a6	key_manager.o (ex libopenthread.a)
   2860	      0	      0	   2860	    b2c	lowpan.o (ex libopenthread.a)
   4943	      0	      0	   4943	   134f	mesh_forwarder.o (ex libopenthread.a)
   7219	      0	      0	   7219	   1c33	mle.o (ex libopenthread.a)
  11449	      0	      0	  11449	   2cb9	mle_router.o (ex libopenthread.a)
     96	      0	      0	     96	     60	mle_tlvs.o (ex libopenthread.a)
    922	      0	      0	    922	    39a	network_data.o (ex libopenthread.a)
   3339	      0	      0	   3339	    d0b	network_data_leader.o (ex libopenthread.a)
    887	      0	      0	    887	    377	network_data_local.o (ex libopenthread.a)
    343	      0	      0	    343	    157	thread_netif.o (ex libopenthread.a)
     96	      0	      0	     96	     60	thread_tlvs.o (ex libopenthread.a)

libopenthread-cli.a
   4264	      4	   2088	   6356	   18d4	cli.o (ex libopenthread.a)
    379	      4	     16	    399	    18f	cli_serial.o (ex libopenthread.a)

libmbedtls.a
   text	   data	    bss	    dec	    hex	filename
    176	      0	    805	    981	    3d5	mbedcrypto.o (ex libmbedtls.a)
  11422	      0	      0	  11422	   2c9e	aes.o (ex libmbedtls.a)
    640	      0	      4	    644	    284	cipher.o (ex libmbedtls.a)
    244	      0	      0	    244	     f4	cipher_wrap.o (ex libmbedtls.a)
    906	      0	      0	    906	    38a	md.o (ex libmbedtls.a)
    202	      0	      0	    202	     ca	md_wrap.o (ex libmbedtls.a)
    732	      0	     20	    752	    2f0	memory_buffer_alloc.o (ex libmbedtls.a)
     26	      8	      0	     34	     22	platform.o (ex libmbedtls.a)
   2714	      0	      0	   2714	    a9a	sha256.o (ex libmbedtls.a)
```