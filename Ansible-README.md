These are the steps used to create a SOF-ELK instance from scratch.  These steps are a good starting point for those wishing to deploy their own SOF-ELK capabilities via these Ansible playbooks.  Obviously, you'd need to adjust these instructions to your environment and platform.

## Common Steps for a VM Build (with class-specific tweaks specified inline)

1. Virtual Machine configuration (only applicable if installing to virtual machine)
    - Name: `SOF-ELK`
        - Classroom build: `FOR572 SOF-ELK`
    - Disable shared folders
    - Disable Default Application host/guest sharing
    - Processors and Memory
        - 4 cores
        - 4096 MB RAM
    - Disable 3D graphics acceleration
    - USB 3.1 Controller
    - Remove Sound
    - Remove Camera
    - Hardware (compatibility) version: whatever is the latest (should be the default)
        Classroom build: one prior to latest or SROC-designated version
    - 500GB SATA HDD, single file, named `SOF-ELK x86.vmdk` or `SOF-ELK ARM.vmdk`
    - One or more CD/DVD-ROM device(s) as needed
        - Classroom build: Three IDE CD/DVD-ROM devices. Disable the two that are not attached to the installer ISO.
    - Isolation
        - Disable drag and drop
        - Disable copy and paste
    - Advanced
        - Disable Side Channel Mitigations (x86 only)
        - UEFI Firmware
2.  Ubuntu 24.04.1 install
    - The Ansible build process works for x86 or ARM systems
        - For x86, use `ubuntu-24.04.1-live-server-amd64.iso`
        - For ARM, use `ubuntu-24.04.1-live-server-arm64.iso`
    - English
    - Update to the new installer
    - Keyboard: English/English
    - Ubuntu Server (minimized)
    - Wait for DHCP IP address assignment
    - No proxy
    - Use default mirror URL
    - Disk configuration
        - Use an entire disk
        - Set up this disk as an LVM group
        - Create Logical Volumes:
            - `swap`: 4G, swap
            - `root`: 200G, ext4, `/`
            - `elasticsearch`: (remainder of LVM allocation), ext4, `/var/lib/elasticsearch`
    - Profile configuration
        - Your name: `ansible`
        - Your servers name: `sof-elk`
        - Pick a username: `ansible`
        - Choose/confirm password: `forensics`
    - Ubuntu Pro: Skip
    - Install OpenSSH server
    - Do not install any server snaps
    - Allow installation to complete
    - Reboot the VM (You may need to re-connect the CD/DVD to allow the `eject` command to complete)
3. Log in as the `ansible` user
    - `sudo apt -y install ansible git`
    - `git clone https://github.com/philhagen/sof-elk /tmp/sof-elk`
    - Change to the desired branch in the cloned repository, e.g. `public/v20241217`, which is the current version and matches these instructions.  This branch will be the same as what is deployed in the completed installation.
        - `cd /tmp/sof-elk/`
        - `git checkout public/v20241217`
    - An Ansible inventory file is provided if you wish to build a single instance with all of the various components co-installed to one VM/system.  If you have a more elaborate environment that in any way differs from the single-host model, you'll need to create an appropriate inventory file, which is beyond the scope of this documentation.
    - `ansible-playbook -K -i /tmp/sof-elk/ansible/local_build.yml /tmp/sof-elk/ansible/sof-elk_single_vm.yml`
        - Provide the `ansible` user's password at the `BECOME password:` prompt
        - Determine if you want to install your own MaxMind GeoIP databases
            - By default, the installation includes December 2022 databases, which have an appropriate license for distribution.
            - If you wish to use the 2022 versions, enter `N` at the prompt regarding GeoIP databases.
            - If you wish to install the latest databases, a free MaxMind GeoIP account ID and license key are needed.
                - [You can learn more about the GeoLite2 databases, as well as sign up for a free MaxMind account by clicking here](https://dev.maxmind.com/geoip/geoip2/geolite2/).
                - To use these, enter `Y` at the prompt and then supply your own account ID and license key.  This will also enable a weekly cron job to keep the databases current.
            - You can also install the 2022 databases now, then run `sudo geoip_bootstrap.sh` after installation is complete to install your own MaxMind account Id and license key.
4. Log out from `ansible` account and log back in as `elk_user`
    - `sudo userdel -r ansible`

## Steps for a Course-specific VM Build

**NOTE: These steps are NOT required for a typical VM build.  These are only used for VMs used in SANS courses.**

### Build a new course-specific VM from scratch

1. Change the sequence for step 3 above to the following:
    - Change to a `class/aaa123/v*` branch
    - Run `ansible-playbook -K -i /tmp/sof-elk/ansible/local_build.yml -e "course_build=aaa123 course_version=Z99" /tmp/sof-elk/ansible/sof-elk_single_vm.yml` (altering course_build and course_version values as needed)
2. After step 4 above, perform any course-specific steps needed to stage evidence files, pre-load data, etc.

### Upgrading a public build to a course-specific version

**NOTE: These steps are NOT required for a typical VM build.  These are only used for VMs used in SANS courses.**

1. Boot the public distribution of the VM.
    - Create a new branch for the course-specific build (e.g. `class/aaa123/v20250321`) and push to GitHub origin
    - Change to the new branch
    - Run `ansible-playbook -K -i /tmp/sof-elk/ansible/local_build.yml -e "course_build=aaa123 course_version=Z99" -t pub2course /tmp/sof-elk/ansible/sof-elk_single_vm.yml`
        - This will use course-specific build instructions, remove sample data, etc.
2. Perform any course-specific steps needed to state evidence files, pre-load data, etc.

## Finalization Steps

1. Run preparation script
    - Log in as `elk_user`
    - `set +o history` (this disables subsequent history tracking)
    - `sudo su -`
    - `set +o history` (in the root shell)
    - `./distro_prep.sh` (in the root shell while in `~/`)
    - Follow prompts
2. Set VM comment with version and username/password
3. Halt (`halt` as root) and power down the VM
4. Take a release candidate snapshot
5. Reboot
6. Test:
    - Data load (`syslog`, `httpdlog`, `netflow`, `passivedns`)
    - `sof-elk_clear.py -i list`
7. Remove release candidate snapshot
8. Manually fix the `.vmx` file:
    - Delete `uuid.bios`
    - Delete `uuid.location`
    - Add `uuid.action = "create"`
    - Set `ide0:1.fileName = "auto detect"` (name may change depending on CD/DVD device)
    - Set `ide0:1.present = "TRUE"` (name may change depending on CD/DVD device)
9. Create 7z archive for distribution (max compression)
    - Ensure the VMware Workstation/Fusion interface does not have the VM selected as 
    - Only include `.vmx` and `*.vmdk` files
