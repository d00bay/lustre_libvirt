# Lustre cluster on libvirt
Instructions to set up a cluster using libvirt

Setting up a client-mds-2 oss Lustre cluster using libvirt guests 

1. Install libvirt according to your host's distribution (example is on Rocky 9.6)
   `sudo dnf install -y epel-release
   sudo dnf install -y bridge-utils virt-top libguestfs-tools bridge-utils virt-viewer qemu-kvm libvirt virt-manager virt-install
   sudo usermod -aG libvirt $USER
   sudo newgrp libvirt`

2. Procure the rocky 8 image [here](https://rockylinux.org/download)
   `wget https://download.rockylinux.org/pub/rocky/8/isos/x86_64/Rocky-8.10-x86_64-minimal.iso
   cp Rocky-8.10-x86_64-minimal.iso /tmp
   chown qemu:qemu /tmp/Rocky-8.10-x86_64-minimal.iso
   `
3. Install first guest
   `virt-install --name client --ram 2048 --vcpus 2 --disk path=/var/lib/libvirt/images/client.qcow2,size=20 --os-variant rocky8 --network bridge=virbr0 --location /tmp/Rocky-8.10-x86_64-minimal.iso --graphics none --console pty,target_type=serial --extra-args="console=ttyS0"`
   
   Walk through the install steps at the console

   Configure dnf to get the required dependencies

   `dnf install epel-release
   dnf config-manager --set-enabled powertools
   dnf update
   dnf group install -y "Development Tools"
   dnf instal -y libmount-devel libyaml-devel json-c-devel`
   
5. Install lustre on first guest
   
