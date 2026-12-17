.. SPDX-License-Identifier: GPL-2.0

vde_switch virtual network
==========================

The simple virtual network from 
:ref:`OpenWrt in Qemu <devtools-openwrt-in-qemu-virtual-network-initialization>`
is a Linux bridge which allows
full communication between the tap interfaces of all virtual instances.
This is not optimal to create not fully meshed setups. One alternative
is to use a modified vde_switch to create user defined links between
each virtual instance.

Components
----------

The test stack consists of the following components:

* one (modified, see below)
  `vde_switch <http://wiki.virtualsquare.org/wiki/index.php/VDE_Basic_Networking>`__
  per instance. You need multiple instances to allow interconnection
  with wirefilter.
* one (unmodified)
  `wirefilter <http://wiki.virtualsquare.org/wiki/index.php/VDE#wirefilter>`__
  per link between hosts.

Concept
-------

vde_switch
~~~~~~~~~~

You should read the `detailed vde_switch parameters
documentation <http://www.linuxhowtos.org/manpages/1/vde_switch.htm>`__.
The main advantage of
`vde_switch <http://wiki.virtualsquare.org/wiki/index.php/VDE_Basic_Networking>`__
over
`uml_switch <http://user-mode-linux.sourceforge.net/old/networking.html>`__
is that any clients can be attached to this virtual switch: QEMU, KVM,
UML, tap interfaces, virtual interconnections, and not just UML
instances.

If the vde_switches were just connected with wirefilter “patch cables”
without modification, we would end up creating a broadcast domain and
switch loops which we don’t want: The goal is to allow the packets to
travel only from one host to it’s neighbor, not further.

To accomplish this, the vde_switch needs to be modified to have
“coloured” ports. The idea is:

* each port has a “colour” (an integer number)
* packets are only passed from ports to others with DIFFERENT colours.
* packets are dropped on outgoing ports if it has the SAME colour as
  the incoming port.

In this concept, the host port can have colour 1 while the
interconnection ports have colour 0. This way, packets can only travel
from the host to (all of) the interconnection ports, or from one
interconnection port to the host port. However packets can not travel
between the the interconnection ports, thus only allowing “one hop”
connections and avoiding switch loops and shared broadcast domains. The
concept is illustrated below:

|image0|

wirefilter
~~~~~~~~~~

The `wirefilter <http://manpages.ubuntu.com/manpages/trusty/man1/wirefilter.1.html>`__
tool where you can simulate various link defects and
limits:

* packet loss
* burst loss
* delay
* duplicates
* bandwidth
* noise (damage to packets)
* mtu
* …

However as the links are only set up bidirectional, interferences can
unfortunately not be simulated with this system.

For advanced testing it might be necessary to apply the aforementioned
link defects to some packets only whereas other packets are able to
traverse the emulated environment unharmed. The ‘ethertype’ patch from
the `Resources`_ section allows to specify an ethertype which wirefilter
will simply forward. It is only available for the old vde2 2.3.1 and
2.3.2 releases and is not part of ``setup-vde.sh``. To apply a packet
loss of 50% to all packets except batman-adv packets, run:

.. code-block:: sh

   wirefilter --ether 0x4305 -l 50

This patch also allows to filter batman-adv packet types. To apply a
packet loss of 50% to all packets except batman-adv ICMP packets, run:

.. code-block:: sh

   wirefilter --ether 0x4305:02 -l 50

You can specify up to 10 packet types (separated by colon).

Installation
------------

The vde_switch from the distributions doesn't support coloured ports.
The
`qemu-batman repository <https://git.open-mesh.org/qemu-batman.git/>`__
contains the patches for the current
`vde-2 <https://github.com/virtualsquare/vde-2>`__ and a script to build
it. It clones vde-2, applies the patches from ``patches/vde-2/`` and
installs it in ``vde/`` of the repository. Neither root rights nor a
system-wide installation are needed:

.. code-block:: sh

  git clone https://git.open-mesh.org/qemu-batman.git
  cd qemu-batman
  ./setup-vde.sh

The patches add the coloured ports and allow frames larger than 1518
bytes (e.g. for an MTU of 1532 on the mesh interfaces).

Start of the environment
------------------------

Virtual network initialization
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

``setup-network.sh`` creates the vde network when ``NETWORK=vde`` is
set. It:

* stops switches and links from an earlier start
* starts one vde_switch per instance. Port 1 has colour 1 and is used
  by the instance. All other ports have colour 0 and are used by the
  links.
* starts one wirefilter per link from ``VDE_LINKS``

Each link in ``VDE_LINKS`` is "A B", followed by optional wirefilter
options. Links are separated by ``;``. Without ``VDE_LINKS``, the
instances are connected as a chain ``1-2-3-...``.

The following example connects 9 instances like in the picture below.
Each instance is connected to its next neighbor and, with 60% packet
loss, to the instance after it:

|image1|

.. code-block:: sh

  links=""
  for i in $(seq 1 8); do
      links="${links}$i $((i + 1));"
  done
  for i in $(seq 1 7); do
      links="${links}$i $((i + 2)) -l 60;"
  done

  NETWORK=vde NUM_SESSIONS=9 VDE_LINKS="${links}" ./setup-network.sh

``NETWORK``, ``NUM_SESSIONS`` and ``VDE_LINKS`` can also be stored in
``run.conf``.

VM instances bringup
~~~~~~~~~~~~~~~~~~~~

The :ref:`run.sh from the OpenWrt environment <devtools-openwrt-in-qemu-vm-instances-bringup>`
connects each instance to port 1 of its switch when ``NETWORK=vde`` is
set:

.. code-block:: sh

  NETWORK=vde NUM_SESSIONS=9 ./run.sh

Automatic test initialization
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The :ref:`test-init.sh from the OpenWrt environment <devtools-openwrt-in-qemu-automatic-test-initialization>`
is always test specific. But it can just
be reused again with this virtual network.

Resources
---------

Patches for old vde2 releases. The patches for the current vde-2 are in
the ``patches/vde-2/`` directory of the qemu-batman repository.

* :download:`vde2-2.2.3_colour.patch`
* :download:`vde2-2.3.1-wirefilter-ethertype.patch`
* :download:`vde2-2.3.1_colour.patch`
* :download:`vde2-2.3.2-wirefilter-ethertype.patch`
* :download:`vde2-2.3.2_colour.patch`
* :download:`vde2-2.3.2_frame_size.patch`

.. |image0| image:: vde_switch.png
.. |image1| image:: mesh.gif
