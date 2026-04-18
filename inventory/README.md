To setup ethernet interfaces, vlan interfaces, bridge interfaces on the NFV server
```
$ ansible-playbook -i ~/iac-iith-ccs-ws008/inventory/hosts.yml -e "target_host=ccs-ws008" playbooks/setup_ethernets.yml
```

```
$ ansible-playbook -i ~/iac-iith-ccs-ws008/inventory/hosts.yml -e "target_host=ccs-ws008" playbooks/setup_bridges.yml
```

To download qcow2 image to the host (bare-metal server or workstation)
```
# cd /var/lib/libvirt/images/
$ wget https://dl.rockylinux.org/pub/rocky/9/images/x86_64/Rocky-9-GenericCloud-Base.latest.x86_64.qcow2
```

To setup SLURM master and login nodes
```
$ ansible-playbook -i ~/iac-iith-ccs-ws008/inventory/hosts.yml -e 'target_host=ccs-ws008' -e '{"lxds_to_provision": ["slurm-ldapsrv", "slurm-master", "slurm-login"]}' playbooks/setup_lxds.yml

$ lxc ls
+---------------+---------+--------------------+------+-----------+-----------+
|     NAME      |  STATE  |        IPV4        | IPV6 |   TYPE    | SNAPSHOTS |
+---------------+---------+--------------------+------+-----------+-----------+
| slurm-ldapsrv | RUNNING | 198.18.1.62 (eth0) |      | CONTAINER | 0         |
+---------------+---------+--------------------+------+-----------+-----------+
| slurm-login   | RUNNING | 198.18.1.65 (eth0) |      | CONTAINER | 0         |
+---------------+---------+--------------------+------+-----------+-----------+
| slurm-master  | RUNNING | 198.18.1.64 (eth0) |      | CONTAINER | 0         |
+---------------+---------+--------------------+------+-----------+-----------+
```

To setup SLURM nfs server and compute VMs
```
$ ansible-playbook -i ~/iac-iith-ccs-ws008/inventory/hosts.yml -e 'target_host=ccs-ws008' -e '{"vms_to_provision": ["slurm-nfssrv", "slurm-comp1", "slurm-comp2", "slurm-comp3"]}' playbooks/setup_vms.yml

$ virsh list
 Id   Name           State
------------------------------
 1    slurm-nfssrv   running
 5    slurm-comp1    running
 6    slurm-comp2    running
 7    slurm-comp3    running
```

To generate CA certificate on ansible control host
```
$ sudo apt install gnutls-bin
$ certtool --generate-privkey --bits 4096 --outfile ./slurm-ldapsrv-ca-key.pem
$ vi slurm-ldapsrv-ca.info
cn = Example Corporation
ca
cert_signing_key
expiration_days = 3650

$ certtool --generate-self-signed --load-privkey ./slurm-ldapsrv-ca-key.pem --template slurm-ldapsrv-ca.info --outfile slurm-ldapsrv-ca.crt
$ ansible-vault edit vault/infra_ca_private_key.yml
```

To setup LDAP server
```
$ ansible-playbook -i ~/iac-iith-ccs-ws008/inventory/hosts.yml -e 'target_host=slurm-ldapsrv' --ask-vault-pass playbooks/setup_ldap_server_openldap.yml
```

To setup LDAP groups on the LDAP server
```
$ ansible-playbook -i ~/iac-iith-ccs-ws008/inventory/hosts.yml -e 'target_host=slurm-ldapsrv' --ask-vault-pass playbooks/setup_ldap_server_groups.yml
```

To setup LDAP users on the LDAP server
```
$ ansible-playbook -i ~/iac-iith-ccs-ws008/inventory/hosts.yml -e 'target_host=slurm-ldapsrv' --ask-vault-pass playbooks/setup_ldap_server_users.yml
```

To setup LDAP client on targets
```
$ ansible-playbook -i ~/iac-iith-ccs-ws008/inventory/hosts.yml -e 'target_host=ldap_clients' --ask-vault-pass playbooks/setup_ldap_client.yml
```


To setup ZFS on NFS server
```
$ ansible-playbook -i ~/iac-iith-ccs-ws008/inventory/hosts.yml -e 'target_host=slurm-nfssrv'  playbooks/setup_zfs.yml
```

To setup ZFS pools on NFS server
```
$ ansible-playbook -i ~/iac-iith-ccs-ws008/inventory/hosts.yml -e 'target_host=slurm-nfssrv'  playbooks/setup_zfs_pools.yml
```

To setup ZFS datasets on NFS server
```
$ ansible-playbook -i ~/iac-iith-ccs-ws008/inventory/hosts.yml -e 'target_host=slurm-nfssrv'  playbooks/setup_zfs_datasets.yml
```

To setup NFS server
```
$ ansible-playbook -i ~/iac-iith-ccs-ws008/inventory/hosts.yml -e 'target_host=slurm-nfssrv'  playbooks/setup_nfs_server.yml
```

To setup NFS shares on NFS server
```
$ ansible-playbook -i ~/iac-iith-ccs-ws008/inventory/hosts.yml -e 'target_host=slurm-nfssrv'  playbooks/setup_nfs_shares_on_server.yml
```

To setup NFS shares on SLURM nodes
```
$ ansible-playbook -i ~/iac-iith-ccs-ws008/inventory/hosts.yml -e 'target_host=nfs_clients'  playbooks/setup_nfs_shares_on_client.yml
```

To create LDAP autofs maps

```
$ ansible-playbook -i ~/iac-iith-ccs-ws008/inventory/hosts.yml -e '{"target_host":"slurm-ldapsrv"}' --ask-vault-pass playbooks/setup_ldap_server_autofs_maps.yml
```

To create LDAP autofs mounts on slurm nodes

```
$ ansible-playbook -i ~/iac-iith-ccs-ws008/inventory/hosts.yml -e '{"target_host":"autofs_mounts"}' --ask-vault-pass playbooks/setup_autofs_mounts.yml
```

### Setting up Slurm cluster on a set of targets {#slurm-cluster}

To create a munge key

```
[maruthisi@siri ~]$ sudo /usr/sbin/mungekey -c -f

maruthisi@siri:~$ sudo ls -l /etc/munge/munge.key
-rw------- 1 root root 128 Mar  2 09:36 /etc/munge/munge.key


maruthisi@siri:~$ sudo base64 /etc/munge/munge.key
  <copy munge.key.b64 CONTENT>

maruthisi@siri:~$ cd ~/iac-iith-ccs-ws008/inventory/
maruthisi@siri:k8s-slurm-ccs-ws008$ mkdir -p vault
maruthisi@siri:k8s-slurm-ccs-ws008$ ansible-vault create vault/munge.yml
munge_key_b64: |
  <PASTE CONTENTS OF munge.key.b64 HERE>
```

To install and configure munge on all relevant nodes

```
$ ansible-playbook -i ~/iac-iith-ccs-ws008/inventory/hosts.yml -e '{"target_host":["munge_nodes"]}' --ask-vault-pass playbooks/setup_munge.yml
```

To install and configure mariadb (for accounting) on master node

```
$ ansible-playbook -i ~/iac-iith-ccs-ws008/inventory/hosts.yml -e '{"target_host":["slurm-master"]}' --ask-vault-pass playbooks/setup_slurm_database_server.yml
```

To install and configure slurmdbd and slurmctld on master node

```
$ ansible-playbook -i ~/iac-iith-ccs-ws008/inventory/hosts.yml -e '{"target_host":["slurm-master"]}' --ask-vault-pass playbooks/setup_slurm_master.yml
```

To install and configure slurmd on all compute nodes

```
$ ansible-playbook -i ~/iac-iith-ccs-ws008/inventory/hosts.yml -e '{"target_host":["slurm_compute_nodes"]}' playbooks/setup_slurm_compute.yml
```

To install and configure slurm on login node

```
$ ansible-playbook -i ~/iac-iith-ccs-ws008/inventory/hosts.yml -e '{"target_host":["slurm_login_nodes"]}' playbooks/setup_slurm_login.yml
```


