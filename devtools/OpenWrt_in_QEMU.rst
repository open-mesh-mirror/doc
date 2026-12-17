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
extracted and copied to the path with the other scripts.

Start scripts for the simple environment
----------------------------------------

The virtual instances and the virtual network will be started using a
set of simple scripts. This simplifies everything and makes the setup
more reproducible.

.. _devtools-openwrt-in-qemu-virtual-network-initialization:

Virtual network initialization
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The virtual network (bridge br-qemu with 3 tap devices) has to be
started first to have a simple network. All devices in this virtual
network can talk to each other - which is not optimal for tests but
enough for a start. More complex network setups can be on the pages
:doc:`Vde_switch_virtual_network` and :doc:`Advanced_Bridge_virtual_network`.

The tap interfaces will be created with access rights for the current
user. This allows the qemu instance to start up without being root.

.. code-block:: sh

  cat > virtual-network.sh << "EOF"
  #! /bin/sh

  USER="$(whoami)"
  BRIDGE=br-qemu
  NUM_SESSIONS=3

  sudo ip link add "${BRIDGE}" type bridge
  for i in $(seq 1 "${NUM_SESSIONS}"); do
          sudo ip tuntap add dev tap$i mode tap user "$USER"
          sudo ip link set tap$i up
          sudo ip link set tap$i master "${BRIDGE}"
  done

  sudo ip link set "${BRIDGE}" up
  sudo ip addr replace 192.168.251.1/24 dev "${BRIDGE}"
  EOF

  chmod +x virtual-network.sh

The bridge requires root rights. When this is not possible (for example
for automated tests), ``run.sh`` can instead connect all instances
through a QEMU multicast socket on the loopback interface. This also
creates a single broadcast domain but neither needs root rights nor
``virtual-network.sh``. It is selected with ``NETWORK=mcast``. The host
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

The script must be started from the shared path. It is used to share
things like a precompiled batman-adv.ko and other tools. All settings
at the top of the script can be overridden from the environment, e.g.
``NUM_SESSIONS=2 ./run.sh``.

.. code-block:: sh

  cat > run.sh << "EOF"
  #! /bin/bash
  #
  # Start the virtual instances.
  #
  # Interactive (default), inside a screen session:
  #   ./run.sh
  #
  # Batch, e.g. for automated tests:
  #   BATCH=1 ./run.sh
  #
  # Settings can be overridden from the environment, e.g.
  #   IMAGE=debian KERNEL=build/arch/x86/boot/bzImage NUM_SESSIONS=2 BATCH=1 ./run.sh

  SHARED_PATH="${SHARED_PATH:-$(pwd)}"
  NUM_SESSIONS="${NUM_SESSIONS:-3}"
  IMAGE="${IMAGE:-openwrt}"
  KERNEL="${KERNEL:-linux-next/arch/x86/boot/bzImage}"
  # tap: bridge from virtual-network.sh (needs root once)
  # mcast: QEMU multicast hub on the host loopback, no root needed
  NETWORK="${NETWORK:-tap}"
  BATCH="${BATCH:-0}"
  TIMEOUT="${TIMEOUT:-300}"
  # fail a batch run when the console log contains one of these
  SPLAT_REGEX="${SPLAT_REGEX:-BUG:|WARNING:|Oops|Kernel panic|KASAN|UBSAN|KCSAN|kmemleak|INFO: task .* blocked|possible recursive locking|circular locking}"

  BOOTARGS=()
  case "${IMAGE}" in
  openwrt)
      BASE_IMG="${BASE_IMG:-openwrt-x86-64-combined-ext4.img}"
      BASE_IMG_FMT=raw
      BOOTARGS+=("-serial" "chardev:charconsole0")
      ;;
  debian)
      BASE_IMG="${BASE_IMG:-debian.qcow2}"
      BASE_IMG_FMT=qcow2
      BOOTARGS+=("-bios" "qboot/build/bios.bin")
      BOOTARGS+=("-kernel" "${KERNEL}")
      BOOTARGS+=("-append" "root=/dev/sda rw console=hvc0 nokaslr tsc=reliable no_timer_check noreplace-smp rootfstype=ext4 rcupdate.rcu_expedited=1 reboot=t pci=lastbus=0 i8042.direct=1 i8042.dumbkbd=1 i8042.nopnp=1 i8042.noaux=1 no_hash_pointers")
      BOOTARGS+=("-device" "virtconsole,chardev=charconsole0,id=console0")
      ;;
  *)
      echo "unknown IMAGE ${IMAGE}" >&2
      exit 1
      ;;
  esac

  if [ "${BATCH}" = 0 ] && [ -z "${STY}" ]; then
      echo "must be started inside a screen session (or use BATCH=1)" >&2
      exit 1
  fi

  if [ "${NETWORK}" = tap ]; then
      for i in $(seq 1 "${NUM_SESSIONS}"); do
          if [ ! -e "/sys/class/net/tap${i}" ]; then
              echo "virtual-network.sh must be started first to create tap$i interface (or use NETWORK=mcast)" >&2
              exit 1
          fi
      done
  fi

  mkdir -p machines
  chattr +C machines 2>/dev/null || true
  rm -f machines/batch machines/barrier-* machines/console*.log machines/*.sock

  if [ "${BATCH}" != 0 ]; then
      # tells test-init.sh in the guests to run the test and power off
      echo "${NUM_SESSIONS}" > machines/batch
  fi

  pids=()
  for i in $(seq 1 "${NUM_SESSIONS}"); do
      twodigit_id="$(echo $i|awk '{ printf "%02X", $1 }')"
      mac=02:ba:de:af:fe:"${twodigit_id}"

      case "${NETWORK}" in
      tap)
          MESH_NIC="tap,ifname=tap$i,script=no,downscript=no,model=virtio,mac=${mac}"
          ;;
      mcast)
          MESH_NIC="socket,mcast=230.0.0.1:1234,localaddr=127.0.0.1,model=virtio,mac=${mac}"
          ;;
      *)
          echo "unknown NETWORK ${NETWORK}" >&2
          exit 1
          ;;
      esac

      if [ "${BATCH}" = 0 ]; then
          # console + monitor on the tty of the screen window
          CONSOLE=("-chardev" "stdio,id=charconsole0,mux=on,signal=off,logfile=machines/console$i.log"
               "-mon" "chardev=charconsole0,mode=readline")
          LAUNCH=(screen)
      else
          # console on a socket, attach with:
          #   socat -,raw,echo=0,escape=0x1d UNIX-CONNECT:machines/console1.sock
          CONSOLE=("-chardev" "socket,id=charconsole0,path=machines/console$i.sock,server=on,wait=off,logfile=machines/console$i.log"
               "-no-reboot"
               "-device" "pvpanic" "-action" "panic=exit-failure")
          LAUNCH=(timeout "${TIMEOUT}")
      fi

      qemu-img create -q -b "$(realpath "${BASE_IMG}")" -f qcow2 -F "${BASE_IMG_FMT}" machines/root.cow$i
      "${LAUNCH[@]}" qemu-system-x86_64 -enable-kvm -name "instance${i}" \
          -display none -no-user-config -nodefaults \
          -m 512M,maxmem=2G,slots=2 -device virtio-balloon \
          -cpu host -smp 2 -machine q35,accel=kvm,usb=off,dump-guest-core=off \
          -device virtio-scsi-pci \
          -device scsi-hd,drive=drive0 \
          -drive file=machines/root.cow$i,if=none,id=drive0,cache=unsafe,discard=unmap \
          -nic "${MESH_NIC}" \
          -nic user,model=virtio,mac=06:ba:de:af:fe:"${twodigit_id}" \
          -virtfs local,path="${SHARED_PATH}",security_model=none,mount_tag=host \
          -gdb tcp:127.0.0.1:$((23000+$i)) \
          -device virtio-rng \
          -device virtio-serial,id=virtio-serial \
          -monitor unix:machines/monitor$i.sock,server=on,wait=off \
          "${CONSOLE[@]}" \
          "${BOOTARGS[@]}" &
      pids+=($!)
      sleep 1
  done

  if [ "${BATCH}" = 0 ]; then
      wait
      exit 0
  fi

  # collect exit codes; a failed instance stops all others
  declare -A rcs
  stopped=""
  for _ in "${pids[@]}"; do
      wait -n -p pid
      rc=$?
      for i in $(seq 1 "${NUM_SESSIONS}"); do
          [ "${pids[$((i - 1))]}" = "$pid" ] && rcs[$i]=$rc
      done
      if [ "$rc" != 0 ] && [ -z "$stopped" ]; then
          stopped="$pid"
          for p in "${pids[@]}"; do
              kill "$p" 2>/dev/null
          done
      fi
  done

  ret=0
  for i in $(seq 1 "${NUM_SESSIONS}"); do
      rc="${rcs[$i]}"
      log=machines/console$i.log
      result="$(sed -n 's/.*TEST-RESULT: \([0-9]*\).*/\1/p' "$log" | tail -n 1)"

      if [ -n "$stopped" ] && [ "${pids[$((i - 1))]}" != "$stopped" ] && [ -z "$result" ]; then
          echo "instance$i: STOPPED (other instance failed)"
          ret=1
      elif [ "$rc" = 124 ]; then
          echo "instance$i: FAIL (timeout after ${TIMEOUT}s)"
          ret=1
      elif [ "$rc" != 0 ]; then
          echo "instance$i: FAIL (qemu exit code $rc, guest panic?)"
          ret=1
      elif [ -z "$result" ]; then
          echo "instance$i: FAIL (no TEST-RESULT line)"
          ret=1
      elif [ "$result" != 0 ]; then
          echo "instance$i: FAIL (TEST-RESULT: $result)"
          ret=1
      elif grep -qE "${SPLAT_REGEX}" "$log"; then
          echo "instance$i: FAIL (kernel splat)"
          ret=1
      else
          echo "instance$i: OK"
      fi
      grep -E "${SPLAT_REGEX}" "$log" | head -n 5 | sed "s/^/instance$i: /"
  done

  rm -f machines/batch
  echo "console logs: machines/console*.log"
  exit "$ret"
  EOF

  chmod +x run.sh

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
marker files in the shared path. A simple example is:

.. code-block:: sh

  cat > test-init.sh << "EOF"
  #! /bin/sh

  # 02:ba:de:af:fe:01 -> 1
  NODE_ID=$((0x$(cut -d: -f6 /sys/class/net/eth0/address)))

  setup() {
      ## Simple batman-adv setup
      rmmod batman-adv || true
      modprobe batman-adv
      batctl routing_algo BATMAN_IV
      batctl if add eth0
      batctl it 5000
      ip link set up dev eth0
      ip link set up dev bat0
      ip addr add 10.0.0.$NODE_ID/24 dev bat0
  }

  # only executed in batch mode
  run_test() {
      for node in $(seq 1 "$(cat /host/machines/batch)"); do
          # give the mesh some time to come up
          for i in $(seq 1 30); do
              ping -c 1 -W 1 10.0.0.$node >/dev/null && break
              sleep 1
          done
          ping -c 1 -W 1 10.0.0.$node
      done
  }

  # wait until all instances reached this point
  barrier() {
      touch /host/machines/barrier-$1-$NODE_ID
      while [ "$(ls /host/machines/barrier-$1-* | wc -l)" -lt "$(cat /host/machines/batch)" ]; do
          sleep 1
      done
  }

  if [ -e /host/machines/batch ]; then
      (set -e; setup; run_test)
      rc=$?
      barrier done
      echo "TEST-RESULT: $rc" > /dev/console
      sync
      poweroff -f
  fi

  setup
  EOF

  chmod +x test-init.sh

.. _devtools-openwrt-in-qemu-start:

Start
-----

Everything can then be started up inside a screen session

.. code-block:: sh

  screen
  ./virtual-network.sh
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

