To setup ethernet interfaces, vlan interfaces, bridge interfaces on the NFV server
```
ansible-playbook -i ~/iac-iith-ccs-ws008/inventory/hosts.yml -e "target_host=ccs-ws008" playbooks/setup_ethernets.yml
```

```
ansible-playbook -i ~/iac-iith-ccs-ws008/inventory/hosts.yml -e "target_host=ccs-ws008" playbooks/setup_bridges.yml
```

To download qcow2 image to the host (bare-metal server or workstation)
```
# cd /var/lib/libvirt/images/
$ wget https://cdimage.debian.org/images/cloud/bookworm/20260210-2384/debian-12-generic-amd64-20260210-2384.qcow2
```

To setup NAT router VM
```
$ ansible-playbook -i ~/iac-iith-ccs-ws008/inventory/hosts.yml -e 'target_host=ccs-ws008' -e '{"vms_to_provision": ["natrtr"]}' playbooks/setup_vms.yml
```

```
$ ansible-playbook -i ~/iac-iith-ccs-ws008/inventory/hosts.yml -e 'target_host="natrtr"' -e 'ansible_ssh_common_args="-o ProxyJump=owner@198.18.1.108"' playbooks/setup_nat_router_using_linux_kernel.yml
```

To setup Core router and DNS server LXDs
```
$ ansible-playbook -i ~/iac-iith-ccs-ws008/inventory/hosts.yml -e 'target_host=ccs-ws008' -e '{"lxds_to_provision": ["coresw", "dnssrv"]}' playbooks/setup_lxds.yml
```

To setup DNS server
```
ansible-playbook -i ~/iac-iith-ccs-ws008/inventory/hosts.yml -e 'target_host="dnssrv"' -e 'ansible_ssh_common_args="-o ProxyJump=owner@198.18.1.108"' playbooks/setup_dns_server_bind9.yml
```

To setup DNS server mappings
```
ansible-playbook -i ~/iac-iith-ccs-ws008/inventory/hosts.yml  -e 'ansible_ssh_common_args="-o ProxyJump=owner@198.18.1.108"' -e 'target_host=dnssrv' playbooks/setup_dns_server_bind9_mappings.yml
```

To setup Core router
```
ansible-playbook -i ~/iac-iith-ccs-ws008/inventory/hosts.yml -e 'target_host="coresw"' -e 'ansible_ssh_common_args="-o ProxyJump=owner@198.18.1.108"' playbooks/setup_core_router_using_linux_kernel.yml
```

To setup LDAP server 
```
ansible-playbook -i ~/iac-iith-ccs-ws008/inventory/hosts.yml -e 'target_host=ccs-ws008' -e '{"lxds_to_provision": ["ldapsrv1"]}' playbooks/setup_lxds.yml
```

To setup hosts in LAN
```
ansible-playbook -i ~/iac-iith-ccs-ws008/inventory/hosts.yml -e 'target_host=ccs-ws008' -e '{"vms_to_provision": ["lanhost0"]}' playbooks/setup_vms.yml
ansible-playbook -i ~/iac-iith-ccs-ws008/inventory/hosts.yml -e 'target_host=ccs-ws008' -e '{"lxds_to_provision": ["lanhost1"]}' playbooks/setup_lxds.yml
```

To setup SLURM nfs server VM
```
ansible-playbook -i ~/iac-iith-ccs-ws008/inventory/hosts.yml -e 'target_host=ccs-ws008' -e '{"vms_to_provision": ["slurm-nfssrv1"]}' playbooks/setup_vms.yml

$ virsh list
 Id   Name                   State
------------------------------------
 3    slurm-nfssrv1          running
```
 
To download qcow2 image to the host (bare-metal server or workstation)
```
# cd /var/lib/libvirt/images/
$ wget https://dl.rockylinux.org/pub/rocky/9/images/x86_64/Rocky-9-GenericCloud-Base.latest.x86_64.qcow2
```

To setup SLURM master and login nodes
```
ansible-playbook -i ~/iac-iith-ccs-ws008/inventory/hosts.yml -e 'target_host=ccs-ws008' -e '{"lxds_to_provision": ["slurm-dbsrv1", "slurm-master1"]}' playbooks/setup_lxds.yml
```

$ lxc ls
+---------------+---------+----------------------+------+-----------+-----------+
| ldapsrv1      | RUNNING | 192.168.0.8 (eth0)   |      | CONTAINER | 0         |
+---------------+---------+----------------------+------+-----------+-----------+
| slurm-dbsrv1  | RUNNING | 192.168.9.61 (eth1)  |      | CONTAINER | 0         |
|               |         | 192.168.1.61 (eth0)  |      |           |           |
+---------------+---------+----------------------+------+-----------+-----------+
| slurm-master1 | RUNNING | 192.168.9.64 (eth1)  |      | CONTAINER | 0         |
|               |         | 192.168.1.64 (eth0)  |      |           |           |
+---------------+---------+----------------------+------+-----------+-----------+
```

To build SLURM packages on slurm master
```
ansible-playbook -i ~/iac-iith-ccs-ws008/inventory/hosts.yml -e 'ansible_ssh_common_args="-o ProxyJump=owner@198.18.1.108"' -e 'target_host=slurm-master1' playbooks/build_slurm_packages.yml
```


To setup SLURM nfs server and compute VMs
```
ansible-playbook -i ~/iac-iith-ccs-ws008/inventory/hosts.yml -e 'target_host=ccs-ws008' -e '{"vms_to_provision": ["slurm-nfssrv1", "slurm-login1", "slurm-comp1", "slurm-comp2", "slurm-comp3"]}' playbooks/setup_vms.yml

$ virsh list
 Id   Name                   State
------------------------------------
 3    slurm-nfssrv1      running
 4    slurm-login1       running
 5    slurm-comp1        running
 6    slurm-comp2        running
 7    slurm-comp3        running
```

To generate CA certificate on ansible control host
```
sudo apt install gnutls-bin
```
```
certtool --generate-privkey --bits 4096 --outfile ./ldapsrv1-ca-key.pem
```

```
vi ./ldapsrv1-ca-key.pem
```
-----BEGIN RSA PRIVATE KEY-----
<copy the private key>
-----END RSA PRIVATE KEY-------

```
ansible-vault edit vault/infra_ca_private_key.yml
```

```
infra_ca_private_key: |
  -----BEGIN RSA PRIVATE KEY-----
  <paste the private key>
  -----END RSA PRIVATE KEY-------
```

To setup LDAP server
```
ansible-playbook -i ~/iac-iith-ccs-ws008/inventory/hosts.yml  -e 'ansible_ssh_common_args="-o ProxyJump=owner@198.18.1.108"' -e 'target_host=ldapsrv1' --ask-vault-pass playbooks/setup_ldap_server_openldap.yml
```

To setup LDAP groups on the LDAP server
```
ansible-playbook -i ~/iac-iith-ccs-ws008/inventory/hosts.yml  -e 'ansible_ssh_common_args="-o ProxyJump=owner@198.18.1.108"' -e 'target_host=ldapsrv1' --ask-vault-pass playbooks/setup_ldap_server_groups.yml
```

To setup LDAP users on the LDAP server
```
ansible-playbook -i ~/iac-iith-ccs-ws008/inventory/hosts.yml -e 'ansible_ssh_common_args="-o ProxyJump=owner@198.18.1.108"' -e 'target_host=ldapsrv1' --ask-vault-pass playbooks/setup_ldap_server_users.yml
```

To setup LDAP client on targets
```
ansible-playbook -i ~/iac-iith-ccs-ws008/inventory/hosts.yml -e 'ansible_ssh_common_args="-o ProxyJump=owner@198.18.1.108"' -e 'target_host=ldap_clients' playbooks/setup_ldap_client.yml
```


To setup ZFS on NFS server
```
ansible-playbook -i ~/iac-iith-ccs-ws008/inventory/hosts.yml -e 'ansible_ssh_common_args="-o ProxyJump=owner@198.18.1.108"' -e 'target_host=slurm-nfssrv1'  playbooks/setup_zfs.yml
```

To setup ZFS pools on NFS server
```
ansible-playbook -i ~/iac-iith-ccs-ws008/inventory/hosts.yml -e 'ansible_ssh_common_args="-o ProxyJump=owner@198.18.1.108"' -e 'target_host=slurm-nfssrv1'  playbooks/setup_zfs_pools.yml
```

To setup ZFS datasets on NFS server
```
ansible-playbook -i ~/iac-iith-ccs-ws008/inventory/hosts.yml -e 'ansible_ssh_common_args="-o ProxyJump=owner@198.18.1.108"' -e 'target_host=slurm-nfssrv1'  playbooks/setup_zfs_datasets.yml
```

To setup NFS server
```
ansible-playbook -i ~/iac-iith-ccs-ws008/inventory/hosts.yml -e 'ansible_ssh_common_args="-o ProxyJump=owner@198.18.1.108"' -e 'target_host=slurm-nfssrv1'  playbooks/setup_nfs_server.yml
```

To setup NFS shares on NFS server
```
ansible-playbook -i ~/iac-iith-ccs-ws008/inventory/hosts.yml -e 'ansible_ssh_common_args="-o ProxyJump=owner@198.18.1.108"' -e 'target_host=slurm-nfssrv1'  playbooks/setup_nfs_shares_on_server.yml
```

To setup NFS client on SLURM nodes
```
ansible-playbook -i ~/iac-iith-ccs-ws008/inventory/hosts.yml -e 'ansible_ssh_common_args="-o ProxyJump=owner@198.18.1.108"' -e 'target_host=nfs_clients'  playbooks/setup_nfs_client.yml
```


To setup NFS shares on SLURM nodes
```
ansible-playbook -i ~/iac-iith-ccs-ws008/inventory/hosts.yml -e 'ansible_ssh_common_args="-o ProxyJump=owner@198.18.1.108"' -e 'target_host=nfs_clients'  playbooks/setup_nfs_shares_on_client.yml
```

To create LDAP autofs maps

```
ansible-playbook -i ~/iac-iith-ccs-ws008/inventory/hosts.yml -e 'ansible_ssh_common_args="-o ProxyJump=owner@198.18.1.108"' -e '{"target_host":"ldapsrv1"}' --ask-vault-pass playbooks/setup_ldap_server_autofs_maps.yml
```

To create LDAP autofs mounts on slurm nodes

```
ansible-playbook -i ~/iac-iith-ccs-ws008/inventory/hosts.yml -e 'ansible_ssh_common_args="-o ProxyJump=owner@198.18.1.108"' -e '{"target_host":"autofs_mounts"}' playbooks/setup_autofs_mounts.yml
```

### Setting up Slurm cluster on a set of targets {#slurm-cluster}

To create a munge key

```
[owner@siri ~]$ sudo /usr/sbin/mungekey -c -f

owner@siri:~$ sudo ls -l /etc/munge/munge.key
-rw------- 1 root root 128 Mar  2 09:36 /etc/munge/munge.key


owner@siri:~$ sudo base64 /etc/munge/munge.key
  <copy munge.key.b64 CONTENT>

owner@siri:~$ cd ~/iac-iith-ccs-ws008/inventory/
owner@siri:ccs-ws008-fence-k8s-slurm$ mkdir -p vault
owner@siri:ccs-ws008-fence-k8s-slurm$ ansible-vault create vault/munge.yml
munge_key_b64: |
  <PASTE CONTENTS OF munge.key.b64 HERE>
```

To install and configure munge on all relevant nodes

```
ansible-playbook -i ~/iac-iith-ccs-ws008/inventory/hosts.yml -e 'ansible_ssh_common_args="-o ProxyJump=owner@198.18.1.108"' -e '{"target_host":["munge_nodes"]}' --ask-vault-pass playbooks/setup_munge.yml
```

To install and configure mariadb (for accounting) on master node

```
ansible-playbook -i ~/iac-iith-ccs-ws008/inventory/hosts.yml -e 'ansible_ssh_common_args="-o ProxyJump=owner@198.18.1.108"' -e '{"target_host":["slurm-dbsrv1"]}' --ask-vault-pass playbooks/setup_slurm_database_server.yml
```

To install and configure slurmdbd and slurmctld on master node

```
ansible-playbook -i ~/iac-iith-ccs-ws008/inventory/hosts.yml -e 'ansible_ssh_common_args="-o ProxyJump=owner@198.18.1.108"' -e '{"target_host":["slurm-master1"]}' --ask-vault-pass playbooks/setup_slurm_master.yml
```

To install and configure slurmd on all compute nodes

```
ansible-playbook -i ~/iac-iith-ccs-ws008/inventory/hosts.yml -e 'ansible_ssh_common_args="-o ProxyJump=owner@198.18.1.108"' -e '{"target_host":["slurm_compute_nodes"]}' playbooks/setup_slurm_compute.yml
```

To install and configure slurm on login node

```
ansible-playbook -i ~/iac-iith-ccs-ws008/inventory/hosts.yml -e 'ansible_ssh_common_args="-o ProxyJump=owner@198.18.1.108"' -e '{"target_host":["slurm_login_nodes"]}' playbooks/setup_slurm_login.yml
```

### Setting up Docker on given host {#docker}

To setup Docker on a target
```
$ ansible-playbook -i ~/iac-iith-ccs-ws008/inventory/hosts.yml -e "target_host=ccs-ws008" playbooks/setup_docker.yml
```

### Setting up Containerd on given host {#containerd}

To setup Containerd on a target
```
$ ansible-playbook -i ~/iac-iith-ccs-ws008/inventory/hosts.yml -e "target_host=ccs-ws008" playbooks/setup_containerd.yml
```

### Setting up Kubernetes cluster {#kubernetes}

To setup VMs for kubernetes cluster
```
ansible-playbook -i ~/iac-iith-ccs-ws008/inventory/hosts.yml -e 'target_host=ccs-ws008' -e '{"vms_to_provision": ["k8s-master1", "k8s-client1"]}' playbooks/setup_vms.yml
```
```
virsh list --all
```
```
 Id   Name           State
------------------------------
 8    k8s-master1     running
 9    k8s-client1     running
```

### Setting up /etc/hosts entries on given hosts {#etc-hosts}

To setup etc/hosts entries on given hosts
```
ansible-playbook -i ~/iac-iith-ccs-ws008/inventory/hosts.yml -e 'ansible_ssh_common_args="-o ProxyJump=owner@198.18.1.108"' -e "target_host=k8s_nodes" playbooks/setup_etc_hosts.yml
```

To setup kubernetes master node(s)
```
ansible-playbook -i ~/iac-iith-ccs-ws008/inventory/hosts.yml -e 'ansible_ssh_common_args="-o ProxyJump=owner@198.18.1.108"' -e "target_host=k8s_master_nodes" playbooks/setup_kubernetes_master.yml
```

To setup kubernetes worker node(s)
```
ansible-playbook -i ~/iac-iith-ccs-ws008/inventory/hosts.yml -e 'ansible_ssh_common_args="-o ProxyJump=owner@198.18.1.108"' -e "target_host=k8s_worker_nodes" playbooks/setup_kubernetes_worker.yml
```

To setup kubernetes client node(s)
```
ansible-playbook -i ~/iac-iith-ccs-ws008/inventory/hosts.yml -e 'ansible_ssh_common_args="-o ProxyJump=owner@198.18.1.108"' -e "target_host=k8s_client_nodes" playbooks/setup_kubernetes_client.yml
```

To setup kubernetes deployment for nginx app
```
ansible-playbook -i ~/iac-iith-ccs-ws008/inventory/hosts.yml -e 'ansible_ssh_common_args="-o ProxyJump=owner@198.18.1.108"' -e "target_host=k8s_client_nodes" playbooks/setup_kubernetes_deployment_nginx.yml
```
