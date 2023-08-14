Welcome to the CustomISO wiki!
## Autobuild SLE Virtual Machines with custom hostname and IP address.
Requires:
* SUMA Autoinstallation Distribution. https://documentation.suse.com/suma/4.3/en/suse-manager/client-configuration/autoinst-distributions.html
* SUMA Autoinstallation Profile. https://documentation.suse.com/suma/4.3/en/suse-manager/client-configuration/autoinst-profiles.html  
** sample profile -- https://github.com/dvosburg/manager-build-profiles/blob/master/AutoYaST/SLES-15-SP4-installation/sles15sp4-from-scratch.xml
* SLE15sp4 full ISO

### Mini ISO instructions
* The following assumes SLE15sp4 ISO is mounted at /mnt. 
* An installation source at http://<suma_server>/ks/dist/sle15sp4.
* An autoyast file at http://<suma_server>/ks/cfg/org/1/label/sles15sp4-from-scratch.

1. Copy files from full ISO
`mkdir -p /tmp/minicd`  

`cp -rp /mnt/boot /tmp/minicd/boot`   

`rm /tmp/minicd/boot/x86_64/*` -- ignore the errors, leaving the directories and their content   

`chmod -R +w /tmp/minicd`   

`cd /tmp/minicd`   


2. Edit isolinux.conf, change the default and add the network, installation source and autoyast file information.
`vi /tmp/minicd/boot/x86_64/loader/isolinux.cfg`
Save the changes to a new file -- `isolinux.template`

Example:  
-- variables: `customHost`, `customIp`, and `customGw` used in this example are required for the scripted method below. For manually creating a boot ISO, replace those variables with your info.

`default Autoyast ## Customized`  

`#Autoyast   ## Customized`  

`label Autoyast  ## Customized`  

`   kernel Linux`  

`   append initrd=initrd showopts hostname=customHost netdevice=eth0 hostip=customIp/24`     `gateway=customGw Nameserver=10.168.1.254 install=http://<suma_server>/ks/dist/sle15sp4`  

`autoyast=http://<suma_server>/ks/cfg/org/1/label/sles15sp4-from-scratch`  
 
`## IP info for example purposes, provide your suma_server`   

3. Now build the ISO:  
`mkisofs -o /tmp/minicd.iso -b boot/x86_64/loader/isolinux.bin -no-emul-boot -boot-load-size 4 -boot-info-table /tmp/minicd`  

4. Copy the newly minted ISO to your hypervisor storage and boot. The installer will be automatically selected. Either wait for the timeout or hit enter and sit back while your new VM is built.

## Mini ISO instructions - Scripted method
### Begin after step 2 from above
* The following assumes SLE15sp4 ISO is mounted at /mnt 
* An installation source at http://<suma_server>/ks/dist/sle15sp4   
* An autoyast file at http://<suma_server>/ks/cfg/org/1/label/sles15sp4-from-scratch
* All performed from the KVM host.

Use the sample code provide in this repo.
