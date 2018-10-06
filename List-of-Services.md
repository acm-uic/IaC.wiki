## Currently Running
| Name | Audience | Running on | Description | Impact | Data Locations | Backup | Dependencies |
|------|----------|------------|-------------|--------|----------------|--------|--------------|
| Web Server | Public | chopin | - | - | - | - | - |
| LDAP | Public | sambaad1(Hypervisor: Sisko), sambaad2(Hypervisor: Sisko), sambaad3(Hypervisor: Deepspace-k7) | Samba LDAP - members logins | 
* Web Server
    * Runs on: chopin
    * Impacts: Linux mirrors
* Samba LDAP
    * Runs on: sambaad1(Hypervisor: Sisko), sambaad2(Hypervisor: Sisko), sambaad3(Hypervisor: Deepspace-k7)
    * Impacts: EVERYTHING that has ACM Logins.
    *
* Linux mirrors
    * Runs on: mozart
    * Depends on web server and mozart nfs server
* Database Server
* SSH
    * Runs on: Chopin
* NFS
    * Runs on Mozart and Deepspace-k7
    * Impacts user home directories, Linux mirrors, backups
* FOG
    * Runs on lighthouse(Hypervisor: Deepspace-k7)
    * Depends on Deepspace-k7
* Router
    * ackem(Hypervisor: aizen)
    * dvorak
    * littlebell
        * Impacts: Internet access from the ACM network
* DNS
    * Runs on: sambaad1(Hypervisor: Sisko), sambaad2(Hypervisor: Sisko), sambaad3(Hypervisor: Deepspace-k7)
    * Impacts: EVERYTHING that uses the internal dns.
* DHCP
    * Runs on: chopin
    * Hypervisor DHCP Server
        * Each hypervisor has its own subnet and DHCP servers for its VMs
* RADIUS
* SAGE2
    * Runs on: medusa
* E-Mail
    * Listserv - Mailman
    * Postfix
    *  Dovecot
* IRC
* Mumble
* Gitlab
    * Runs on chopin
    * Depends on Deepspace-k7 for NFS mounts.
* Hypervisors
    * ESXi
    * libvirt
        * janeway
        * Deepspace-k7
        * Sisko
        * Kirk
        * Picard
        * Aizen
        * Chase
* Minecraft Server
* TS3 Server
    * Runs on: chopin
* ACM API
* Alexa ACM Skills

## Past Services

## Future Services
