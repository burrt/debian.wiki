## Setting up the a SAMBA NAS

Some scribbles on setting up and running a SAMBA NAS on something like a Raspberry Pi.

See [Ubunutu - setting up SAMBA](https://ubuntu.com/tutorials/install-and-configure-samba#1-overview).

### User management

```bash
# -m will create a home dir
$ useradd username
$ passwd username
```
### Group management

```bash
# creating a group
$ groupadd groupname

# adding a user to the group
$ usermod -a -G groupname username
```

### Adding a SAMBA user

You need to add SAMBA users for access controls.

```bash
# -a will let you set the password
$ smbpasswd -a john
```

### Authorization

You can allow only certain user groups to have read-only permissions if you want.
For example, you could create a group called `nas` and have a user called `shared` for read-only permissions.

In your `/etc/samba/smb.conf`:

```
...
[public]
   comment = Pi3 NAS Server
   path = /mnt/nas/all
   browseable = yes
   write list = someadmin
   create mask = 0777
   directory mask = 0777
   public = yes
   force group = nas
   guest ok = no
   valid users = @nas
```

Then restart the service e.g. `service smbd restart`.

### Mounting

Once the SAMBA service is running:

```bash
# for large disks, it can be split up into
# many partitions
$ mount /dev/sda /mnt/nas
```

### Accessing on Windows 10

You might have trouble with accessing it, if so, enable the SMB clients. From Windows Explorer, you should be able to access it e.g. `\\nas\public`.

### Access on Linux

On Ubuntu, you can discover it by:

```bash
$ smbclient -L nas
```

Then you can mount it by:

```bash
$ mount -t cifs -o username=shared //nas/public /mnt/nas
```

### Intel NUC

Running Ubuntu 20.04 on the BXNUC10I5FNH4, the iwlwifi crashes and when no display/peripherals were connected, a hard shutdown was necessary.

* [NixOS wilwifi](https://github.com/NixOS/nixpkgs/issues/40091)
* [iwlwifi bugzilla](https://bugzilla.kernel.org/show_bug.cgi?id=172431)

Used Ethernet instead and no problems occurred thereafter.

