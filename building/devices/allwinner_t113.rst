.. _allwinner_t113:

#################
Allwinner T113-S3
#################
The Allwinner T113-S3 is a dual Cortex-A7 SoC with 128 MiB of DRAM in the
package. OP-TEE supports it with ``PLATFORM=sunxi-sun8i_t113``.

Boot flow
*********
U-Boot SPL loads OP-TEE and U-Boot from its FIT image. OP-TEE starts U-Boot
in the normal world. The U-Boot changes for this flow are not in mainline
U-Boot yet.

OP-TEE takes the top 8 MiB of DRAM: 6 MiB for OP-TEE and its TAs, 2 MiB of
shared memory. The DRAM firewall (SMC, a TZC-380 with Allwinner registers)
keeps the normal world out of the OP-TEE memory.

OP-TEE is the PSCI provider. It starts and stops the second CPU, and resets
(watchdog) and powers off the SoC.

Hardware support
****************
- **HUK**: read from the SID eFuse (``CFG_SUNXI_SID``). On a chip without a
  HUK in the eFuse, the HUK is all zeros and OP-TEE prints a warning.
- **PRNG seed**: the TRNG of the secure Crypto Engine (CE) gives the seed
  (``CFG_SUNXI_CE_TRNG``).
- **Crypto driver**: the secure CE runs MD5, SHA-1, SHA-2, HMAC, AES (ECB,
  CBC, CTR), DES and 3DES (``CFG_SUNXI_CE_CRYPTO_DRIVER``). Other algorithms,
  RSA included, use the software code.

With the crypto driver, the DRAM firewall lets the CE tasks started from the
secure world reach the OP-TEE memory. The tasks started from the normal world
stay out. The two CEs share the clocks and the reset: with the crypto driver,
Linux must not use its CE driver (``sun8i-ce``). Disable the CE node of the
Linux device tree:

.. code-block:: dts

    &crypto {
            status = "disabled";
    };

Configuration
*************
.. list-table::
   :header-rows: 1
   :widths: 30 10 60

   * - Flag
     - Default
     - Description
   * - ``CFG_SUNXI_CONSOLE_UART``
     - 0
     - UART of the OP-TEE console, 0 to 5.
   * - ``CFG_SUNXI_SID``
     - y
     - HUK and die ID from the SID eFuse.
   * - ``CFG_SUNXI_CE_TRNG``
     - y
     - PRNG seed from the CE TRNG.
   * - ``CFG_SUNXI_CE_CRYPTO_DRIVER``
     - n
     - Crypto driver on the secure CE.

Limitations
***********
- ``CFG_INSECURE=n`` needs a non-volatile counter for the REE FS secure
  storage. OP-TEE has no such counter on the T113 yet: it would need RPMB or
  eFuses. Without the counter, OP-TEE cannot load TAs.
- OP-TEE sets every peripheral (SPC) and every DMA channel non-secure. The
  SPC and the DMA controller only check accesses on chips with the secure boot
  eFuse burnt. On such a chip, no peripheral stays secure only.
- The normal world can write the CE clock and reset registers. OP-TEE checks
  them before each use, but it cannot keep the normal world from changing them
  during a task.
- The CE can use the eFuse keys (HUK, SSK, RSSK) as AES keys. On a chip with
  no eFuse burnt, the CE ignores this key selection, so OP-TEE does not use
  it.
