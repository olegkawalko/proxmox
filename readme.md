# Proxmox Guide 

## cloud init

1. installing cloud.img
2. creating vm - `qm create <id> --memory <value (2028) > --name <name> --net0 <name (virtio)>,bridge=vmbr0` - bridge=vmbro0 to connect cm to local lan 
3.  importingk iso as disk to storage `qm importdisk <id> <iso-file> <storage>`
4.  attaching disk to vm with a specific virtual controler `qm set <id> --scsihw <vm controller (virtio-scsi-pci)> --scsi0 <storage:<storage from previous import>`
5.  attaching ide to vm with cloudinit `qm set <id> --ide2 <storage>:cloudinit`
6.  strating booting from disk `qm set <id> --boot order=<vm disk>` - starting asap from system disk, instead of booting from cloudinit conf disk
7. configuring serial0 as socket with socket `qm set <id> --serial0 <socket unix, for logs> --vga serial0` - show eternal logs despite of no ip or so
8. convert to template