# How to: Get started with Veeam Backup Free Edition
https://www.veeam.com/blog/how-to-get-started-with-veeam-backup-free-edition.html
* Free tool for backing up VMs 
* Most popular features: 
  * VeeamZIP – Creates an ad-hoc backup of a running VM, which gives you many benefits such as being able to easily copy a backup to another host without having to power off the original VM
    * must specify the VM you want to backup and where your resulting backup file will go.
    * backup will be deduplicated (within the single VM being backed up) and compressed, resulting in significantly lower backup storage requirements
    * Useful when you need to update, archive or copy a VM to a remote host or test lab
  * Powerful and flexible restores – Supports a number of recovery scenarios, including recovery of an entire VM, guest OS files and individual application items
    * Entire VM- files directly from deduplicated, compressed backups without having to extract the VM from the backup
    * VM disks - if a VM disk becomes corrupted by an OS failure or some other cause, you can simply restore the affected VM disk and connect it to the original or recovered VM
    * Guest OS files 
  * Quick Migration (VMware) – Migrates a live VM between hosts or datastores with minimal downtime and without requiring clusters, shared storage, or even VMware vMotion or Storage vMotion
