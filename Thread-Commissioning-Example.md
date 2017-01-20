  * [Building](#building)
  * [Create a Network](#create-a-network)
  * [Start Commissioner Role](#start-commissioner-role)
  * [Start Joiner Role](#start-joiner-role)
  * [Attach to Network](#attach-to-network)

# Thread Commissioning Example

## Building

The Commissioner and Joiner roles may be enabled as part of the `./configure` process with the `--enable-commissioner` and `--enable-joiner` arguments, respectively.

When using the convenience make files, support for the Commissioner and Joiner roles may be enabled through the `COMMISSIONER` and `JOINER` environment variables as follows:

    $ COMMISSIONER=1 JOINER=1 make -f examples/Makefile-cc2538

## Create a Network

We start this example by first creating a network.

On the Leader/Commissioner:

    > panid 0x1234
    Done
    > ifconfig up
    Done
    > thread start
    Done

... wait a few seconds to become a leader ...

    > state
    leader
    Done

## Start Commissioner Role

On the same device, start the Commissioner role as follows:

    > commissioner start
    Done

Then allow any Joiner with the `ot-psk` passphrase to commission onto the network.

    > commissioner joiner add * ot-psk
    Done

## Start Joiner Role

On a different device, enable the Joiner role with the `ot-psk` passphrase.

On the Joiner:

    > ifconfig up
    Done
    > joiner start ot-psk
    Done

... wait a few seconds ...

    Join success

As a Joiner, the device has successfully authenticated itself with the Commissioner and received the Thread Network credentials.

## Attach to Network

Now let's validate that the device can join the network.

    > thread start
    Done
    > state
    child
    Done
