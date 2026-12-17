.. SPDX-License-Identifier: GPL-2.0

OpenWrt in QEMU
===============

The :ref:`simple emulation architecture <devtools-emulation-environment-architecture>`
can be implemented rather easily using qemu and an x86_64
image from OpenWrt.

|image0|

OpenWrt preparation
-------------------

It is possible to just use an x86_64 which was `downloaded from
OpenWrt’s
servers <https://downloads.openwrt.org/snapshots/targets/x86/64/openwrt-x86-64-combined-ext4.img.gz>`__.
But it is highly recommended to build an own image which:

* enables the routing protocols (like batman-adv) from the
  `openwrt-routing feed <https://git.openwrt.org/?p=feed/routing.git;a=summary>`__.
* enables the 9p filesystem (and virtio)
* integrates its own startup scripts (for automatic test initialization
  and shared path support) via ``files/etc/rc.local``

.. code-block:: sh

  mkdir -p files/etc/
  cat > files/etc/rc.local << "EOF"
  #!/bin/sh

  mkdir -p /host
  mount -t 9p host /host
  [ ! -x /host/test-init.sh ] || /host/test-init.sh
  EOF

The shared path is a folder from the host system which is mapped via 9p
into all virtual instances. It can be used to exchange files between the
instances and the host.

The openwrt build result openwrt-x86-64-combined-ext4.img.gz has to be
extracted and copied to the shared path (see below).

Scripts for the simple environment
----------------------------------

The virtual instances and the virtual network will be started using a
set of simple scripts. This simplifies everything and makes the setup
more reproducible. The scripts are maintained in the
`qemu-batman repository <https://git.open-mesh.org/qemu-batman.git/>`__:

.. code-block:: sh

  git clone https://git.open-mesh.org/qemu-batman.git
  cd qemu-batman

The directory of the repository is also the shared path. The image and
other files for the instances are stored there too. Local defaults for
the scripts (like ``NUM_SESSIONS`` or ``IMAGE``) can be stored in
``run.conf``. The settings are described in the ``README.rst`` of the
repository.

.. _devtools-openwrt-in-qemu-virtual-network-initialization:

Virtual network initialization
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The virtual network (bridge br-qemu with one tap device per instance) has to be
started first to have a simple network. All devices in this virtual
network can talk to each other - which is not optimal for tests but
enough for a start. More complex network setups can be on the pages
:doc:`Vde_switch_virtual_network` and :doc:`Advanced_Bridge_virtual_network`.

The tap interfaces will be created with access rights for the current
user. This allows the qemu instance to start up without being root.

.. code-block:: sh

  ./setup-network.sh

It creates one tap interface per instance (``NUM_SESSIONS``). Existing
interfaces are kept. The script can therefore be started again when
more instances are needed.

The bridge requires root rights. When this is not possible (for example
for automated tests), ``run.sh`` can instead connect all instances
through a QEMU multicast socket on the loopback interface. This also
creates a single broadcast domain but neither needs root rights nor
``setup-network.sh``. It is selected with ``NETWORK=mcast``. The host
cannot reach the instances over this network.

.. _devtools-openwrt-in-qemu-vm-instances-bringup:

VM instances bringup
~~~~~~~~~~~~~~~~~~~~

Each instance will need to write to the provided image. If the same
image is specified as drive for each instance then writes to this file
would conflict and data corruption be the result. To avoid this, each
instance gets its own (copy on write) snapshot of the base image.

The script has two modes:

interactive (default)
  The instances must be started inside a screen session. Each instance
  ends up in its own screen window. This allows access to the serial
  console and the QEMU monitor (``Ctrl-a c``) of each instance while
  having each instance’s output separated from each other.

batch (``BATCH=1``)
  No screen session is needed. The instances run in the background, the
  test in ``test-init.sh`` is started automatically and the script waits
  until all instances powered off. Its exit code tells whether the test
  passed. This mode can be used from scripts or by coding agents. See
  :ref:`devtools-openwrt-in-qemu-batch-mode`.

The qemu instance is started in a rather specific way to enable all
features which might be needed during the test:

* KVM is enabled to speed up the virtual instances (by avoiding slow
  emulation as much as possible)
* no graphic display is activated
* serial output is enabled for kernel output and login shell
* the serial output is also written to ``machines/console<N>.log``
* 2 core SMP is activated to better see effects of multicore systems
* 512 MB RAM is provided to the virtual instance
  (`KSM <https://en.wikipedia.org/wiki/Kernel_same-page_merging>`__
  should be activated in setups with larger number of virtual
  instances)
* a NIC is connected to the tap interface (from the virtual network) to
  transport mesh (and other) traffic
* a user NIC is created to transport (NAT’ed) traffic to/from the
  internet
* a shared path from host is provided for the client
* the qemu gdb server is enabled to allow
  :doc:`kernel debugging <Kernel_debugging_with_qemu\'s_GDB_server>`
* an additional QEMU monitor is available on the unix socket
  ``machines/monitor<N>.sock``. Scripts can use it without touching the
  console, e.g. ``echo "info status" | socat - UNIX-CONNECT:machines/monitor1.sock``

``run.sh`` must be started from the shared path. The image is selected
with ``IMAGE`` (``openwrt`` by default). ``run.sh`` stops with an error
when the image is missing.

.. _devtools-openwrt-in-qemu-automatic-test-initialization:

Automatic test initialization
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The test-init.sh script in the SHARED_PATH can be used to automatically
initialize the test setup during boot.

In batch mode, the script must also run the actual test, print the
result and power off the instance. ``run.sh`` signals the batch mode
through the file ``machines/batch`` in the shared path. It contains the
number of instances. The result must be printed as ``TEST-RESULT: <exit
code>`` on ``/dev/console``. The instances can wait for each other with
marker files in the shared path.

The ``examples/`` directory of the repository contains an example which
uses this structure. It can be copied to ``test-init.sh`` and adjusted
for the test.

.. _devtools-openwrt-in-qemu-start:

Start
-----

Everything can then be started up inside a screen session

.. code-block:: sh

  screen
  ./setup-network.sh
  ./run.sh

The instances can be stopped with ``quit`` in their QEMU monitor.

.. _devtools-openwrt-in-qemu-batch-mode:

Batch mode
~~~~~~~~~~

A test can also run without any interaction:

.. code-block:: sh

  NETWORK=mcast BATCH=1 TIMEOUT=300 ./run.sh

It prints one line per instance and exits with 0 only when all
instances passed:

::

  instance1: OK
  instance2: OK
  console logs: machines/console*.log

An instance fails when:

* it did not power off within ``TIMEOUT`` seconds
* the guest kernel panicked (reported by the pvpanic device, requires
  ``CONFIG_PVPANIC`` and ``CONFIG_PVPANIC_MMIO`` in the guest kernel)
* ``TEST-RESULT`` is missing or not 0
* the console log contains a kernel splat (``BUG:``, ``WARNING:``,
  KASAN, lockdep, ...). The patterns can be changed with ``SPLAT_REGEX``.

When one instance fails, the other instances are stopped too. The
consoles stay reachable while a batch run is active:

.. code-block:: sh

  socat -,raw,echo=0,escape=0x1d UNIX-CONNECT:machines/console1.sock

.. |image0| image:: openwrt_in_qemu.svg

