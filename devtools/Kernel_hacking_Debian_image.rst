.. SPDX-License-Identifier: GPL-2.0

Kernel hacking Debian image
===========================

The :doc:`OpenWrt image <OpenWrt_in_QEMU>` is an easy way to start multiple
virtual instances. But these instances usually don’t provide the
required infrastructure to test kernel modules extensively. And it also
depends on special toolchains to prepare the used tools/modules which
should tested.

It is often easier to use the same operating system in the virtual
environment and on the host. Only the kernel is modified here to provide
the necessary helpers for in-kernel development.

An interested reader might even extend this further to only provide a
modified kernel and use the currently running rootfs also in the virtual
environment. Such an approach is used in `hostap's test
vm <https://w1.fi/cgit/hostap/tree/tests/hwsim/vm>`__ but it is out of
scope for this document.

Create an Image
---------------

The debian root filesystem is used here to a minimal system to boot and
run the test programs. It is a simple ext4 filesystem with only
userspace components from Debian. The configuration is changed to:

* automatically mount the shared folder
* automatically set up a static IPv4 address and hostname on bootup
* start a test-init.sh script from the shared folder on bootup
* disable root password
* prefer batctl binary from shared folder’s batctl subdirectory instead
  of virtual environment binary

The image is created by ``setup-debian-image.sh`` from the
`qemu-batman repository <https://git.open-mesh.org/qemu-batman.git/>`__. It uses ``mmdebstrap``
and ``mke2fs`` and doesn’t need root rights:

.. code-block:: sh

  ./setup-debian-image.sh

The SSH keys from ``ssh-add -L`` are added for the root user. An
existing image is kept. ``FORCE=1`` creates it again.

Kernel compilation
------------------

Any recent kernel can be used for the setup. We will use linux-next here
to get the most recent development kernels. It is cloned to
``linux-next/`` in the shared path and built for x86_64.

The kernel will be build to enhance the virtualization and debugging
experience. It is configured with:

* basic kernel features
* support for necessary drivers
* kernel hacking helpers
* kernel address + undefined sanitizers
* support for hwsim

.. code-block:: sh

  # make sure that libelf-dev is installed or module build will fail with something like "No rule to make target 'net/batman-adv/bat_algo.o'"
  ./setup-linux-next.sh

The configuration is stored in ``kernel.config`` in the repository. It
is applied on top of ``allnoconfig`` and ``kvm_guest.config``. The
script stops when an option from it doesn’t end up in the final
``.config``. Additional fragments can be given as parameter, e.g.
``kernel-kcsan.config`` to replace KASAN with KCSAN. An existing
``linux-next/`` is not updated by the script.

Build the BIOS
--------------

The (sea)bios used by qemu is nice to boot all kind of legacy images but
reduces the performance for booting a paravirtualized Linux system.
Something like qboot works better for this purpose:

.. code-block:: sh

  ./setup-qboot.sh

.. _devtools-hacking-debian-image-building-the-batman-adv-module:

Building the batman-adv module
------------------------------

The kernel module can be build outside the virtual environment and
shared over the 9p mount. The path to the kernel sources have to be
provided to the make process

.. code-block:: sh

  make KERNELPATH="$(pwd)/../linux-next"

The kernel module can also be compiled in a way which creates better
stack traces and increases the usability with (k)gdb:

.. code-block:: sh

  make EXTRA_CFLAGS="-fno-inline -Og -fno-optimize-sibling-calls -fno-reorder-blocks -fno-ipa-cp-clone -fno-partial-inlining" KERNELPATH="$(pwd)/../linux-next" V=1

Start of the environment
------------------------

The scripts of the :doc:`OpenWrt environment <OpenWrt_in_QEMU>` are
reused.

Virtual network initialization
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The
:ref:`setup-network.sh from the OpenWrt environment <devtools-openwrt-in-qemu-virtual-network-initialization>`
can be reused again.

VM instances bringup
~~~~~~~~~~~~~~~~~~~~

The
:ref:`run.sh from the OpenWrt environment <devtools-openwrt-in-qemu-vm-instances-bringup>`
is used with ``IMAGE=debian``. It uses the image “debian.qcow2”
which was created for our new environment. The image doesn’t contain
a bootloader or kernel. The kernel and qboot are supplied directly to
qemu. Their paths can be changed with ``KERNEL`` and ``QBOOT``.
``run.sh`` stops with an error when one of them is missing.
With qemu 4.0.0 (or later), ``KERNEL=linux-next/vmlinux`` can be used
instead of the bzImage.

The image can be stored as default in ``run.conf``:

.. code-block:: sh

  echo ': "${IMAGE:=debian}"' >> run.conf

Automatic test initialization
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The
:ref:`test-init.sh from the OpenWrt environment <devtools-openwrt-in-qemu-automatic-test-initialization>`
is always test specific. But its main functionality and the structure
for the batch mode are still the same as before. The repository
contains an example for the Debian image:

.. code-block:: sh

  cp examples/test-init-debian.sh test-init.sh

When batman-adv is built into the kernel (``CONFIG_BATMAN_ADV=y``), the
``rmmod``/``insmod`` lines must be dropped. A complete test then runs
without root rights or a screen session:

.. code-block:: sh

  IMAGE=debian NETWORK=mcast NUM_SESSIONS=2 BATCH=1 ./run.sh

Start
~~~~~

The startup method
:ref:`from the OpenWrt environment <devtools-openwrt-in-qemu-start>`
should be used here.
