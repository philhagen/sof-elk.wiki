[[https://github.com/philhagen/sof-elk/blob/main/lib/sof-elk_logo_sm.png|alt="SOF-ELK Logo"]]

## Background

This page contains details for the SOF-ELK® (Security Operations and Forensics Elasticsearch, Logstash, Kibana) VM.
The VM is provided as a community resource but is covered at varying depths in the following SANS courses and workshops:

* [SANS FOR572, Advanced Network Forensics and Analysis](https://for572.com/course)
* [SANS FOR509, Cloud Forensics and Incident Response](https://for572.com/for509)
* [SANS FOR589, Cybercrime Intelligence](https://for572.com/for589)
* [SANS Aviata Cloud Solo Flight Challenge](https://for572.com/aviata)

The VM is also used in the following courseware and/or other instructional materials:

* [XINTRA Attacking and Defending Azure & M365](https://for572.com/95qb0)

All parsers and dashboards for this VM are now maintained [in the project's Github repository](https://for572.com/sof-elk-git).

## Download

The latest version of the VM itself is available using the links below:
* x86 version for Intel-based processors: [https://for572.com/sof-elk-x86-vm](https://for572.com/sof-elk-x86-vm)
* ARM version for Apple M-series and other ARM processors: [https://for572.com/sof-elk-arm-vm](https://for572.com/sof-elk-arm-vm)

**NOTE**: This virtual machine version was shipped with an error in the SSH service configuration, so you cannot use ssh to access it upon first boot.  To fix this, log in as `elk_user` at the console and run `sudo sof-elk_update.sh`.  This will be addressed in a future release.  Reported in [Issue #345](https://github.com/philhagen/sof-elk/issues/345) and fixed in [Commit c5a103b](https://github.com/philhagen/sof-elk/commit/c5a103beddddd7850431ae821446d8fde7c6858b).

## Latest Distribution Vitals

* Basic details on the distribution
    * VM is a Ubuntu 24.04.2 base with all OS updates as of 2025-06-08
    * Includes Elastic stack components v9.1.0
    * Configuration files are from the "public/v20250806" branch of this Github repository
* Metadata
    * x86 processor version
        * Filename: `Public SOF-ELK x86 v20250806.7z`
        * File size: `2,703,034,714` bytes
        * MD5: `733cf63346c31779c586a6d97b34ba91`
        * SHA256: `9f58e6d34ef0109489010ff0334a47ca9b56fdab8c1d1f63a0507b8ebc1aaf30`
    * ARM processor version
        * Filename: `Public SOF-ELK ARM v20250806.7z`
        * File size: `2,579,275,720` bytes
        * MD5: `bb4ad5143398bad210166c3ec1eda17b`
        * SHA256: `6eb69bfa763f0683df549b09ce155078f398de664c13a260af5ee1b38f7ab103`

## General Information

* The VM was created with VMware Fusion v13.6.3 and ships with virtual hardware v21.
    * If you're using an older version of VMware Workstation/Fusion/Player, you will likely need to convert the VM back to a previous version of the hardware.
    * Some VMware software provides this function via the GUI, or you may find the [free "VMware vCenter Converter" tool](https://www.vmware.com/products/cloud-infrastructure/converter) helpful.
* The VM is deployed with the "NAT" network mode enabled
* Credentials:
    * username: `elk_user`
        * password: `forensics`
        * has sudo access to run ALL commands
* SOF-ELK ingests files placed in the subdirectories of the `/logstash/` directory on the filesystem.  Each subdirectory corresponds to a different type of input.  The specific inputs, along with any applicable creation or preprocessing steps are detailed on the [Inputs and Preprocessing](Inputs-Preprocessing) page.
    * **NOTE**: Be aware that loading a large number of files at once (thousands or more) may result in overloading the system with too many open file handles.  This kind of data set is occasionally seen with some cloud provider logs.  In this case, you may need to concatenate the source files into one before placing the combined file into the appropriate directory noted above.
* Commands to be familiar with:
    * `/usr/local/sbin/sof-elk_clear.py`: DESTROY contents of the Elasticsearch database.  Most frequently used with an index name base (e.g. `sof-elk_clear.py -i logstash` to delete all data from the Elasticsearch `logstash-*` indexes.)  Other options detailed with the `-h` flag.
    * `/usr/local/sbin/sof-elk_update.sh`: Update the SOF-ELK® configuration files from the Github repository.  (Requires `sudo`.)
* Files to be familiar with:
    * `/etc/logstash/conf.d/*.conf`: Symlinks to github-based configuration files that handle input, preprocessing, parsing, postprocessing, and output of log events.
    * `/usr/local/sof-elk/*`: Clone of the [project Github repository](https://for572.com/sof-elk-git), with the `public/v*` branch corresponding to the virtual machine's release version.

## How to Use

* Extract the compressed archive to your host system
* Open and boot the VM
* Log into the VM with the `elk_user` credentials (see above)
    * Logging in via SSH recommended, but if using the console login and a non-US keyboard, run `sudo loadkeys uk`, replacing `uk` as needed for your local keyboard mapping
* `cd` to one of the `/logstash/*/` directories as appropriate
* Place files in this location
    * Mind the above warning about the year for syslog data.
* Open the main Kibana dashboard using the Kibana URL shown in the pre-authentication screen, `http://<ip_address>:5601`
    * This dashboard gives a basic overview of what data has been loaded and how many records are present
    * Be sure to set the necessary time frame for your data
    * There are several stock dashboards included at the link near the top of the Introduction dashboard
* Wait for Logstash to parse the input files, load the appropriate dashboard URL, and start interacting with your data

## Ingesting Archived NetFlow

* To ingest existing `nfcapd`-created NetFlow evidence, it must be parsed into a specific format.  The included `nfdump2sof-elk.sh` script will take care of this.
    * Read from single file: `nfdump2sof-elk.sh -r /path/to/netflow/nfcapd.201703190000 -w /logstash/nfarch/inputfile_1.txt`
    * Read recursively from directory: `nfdump2sof-elk.sh -r /path/to/netflow/ -w /logstash/nfarch/inputfile_2.txt`
    * Optionally, you can specify the IP address of the exporter that created the flow data: `nfdump2sof-elk.sh -e 10.3.58.1 -r /path/to/netflow/ -w /logstash/nfarch/inputfile_3.txt`
* To ingest existing AWS VPC Flow data files in JSON format, use the included `aws-vpcflow2sof-elk.sh` script.
    * Read recursively from directory: `aws-vpcflow2sof-elk.sh -r /path/to/aws-vpcflow/ -w /logstash/nfarch/aws-vpcflow_1.txt`
* To ingest existing GCP VPC Flow data files in JSON format, use the included `azure-flow2sof-elk.py` script.  This transparently handles both the latest Virtual Network flow and legacy VPC flow formats.
    * Read from single file: `azure-flow2sof-elk.py -r /path/to/azure-flow/file1.json -w /logstash/nfarch/azure-flow_1.txt`
    * Read recursively from directory: `azure-flow2sof-elk.py -r /path/to/azure-flow/ -w /logstash/nfarch/azure-flow_2.txt`

## Sample Data Included

* Syslog data in `~elk_user/sample_evidence/lab-2.3_source_evidence.zip`
    * Unzip this file first, such as `cd ~elk_user/sample_evidence/ ; unzip lab-2.3_source_evidence.zip`
    * Then unzip each of the resulting files **into the `/logstash/*/` subdirectory indicated below**, such as: `unzip -d /logstash/syslog/ ~elk_user/sample_evidence/lab-2.3_source_evidence/<file>`
        | Source file | Ingest Directory | Kibana Dashboard | Elasticsearch Index (Kibana Discover) | 
        | -- | -- | -- | -- |
        | `proxy_squid_logs.zip` | `/logstash/httpd/` | HTTPD Log | `httpdlog` |
        | `proxy_system_logs.zip` | `/logstash/syslog/` | Syslog | `logstash` |
        | `commonuse_windows_logs.zip` | `/logstash/syslog/` | Eventlog | `evtxlogs` |
        | `muse_logs.zip` | `/logstash/syslog/` | Syslog | `logstash` |
        | `fw-router_logs.zip` | `/logstash/syslog/` | Syslog | `logstash` |
    * Use the time frame `2013-06-08 15:00:00` to `2013-06-08 23:30:00` to examine this data.
* NetFlow data in `~elk_user/sample_evidence/lab-3.1_source_evidence.zip`
    * Unzip this file first, such as `cd ~elk_user/sample_evidence/ ; unzip lab-3.1_source_evidence.zip`
    * Then use the `nfdump2sof-elk.sh` script and write output **to the `/logstash/nfarch/` directory**, such as: `cd /home/elk_user/sample_evidence/lab-3.1_source_evidence/ ; nfdump2sof-elk.sh -e 10.3.58.1 -r netflow/ -w /logstash/nfarch/lab-3.1_netflow.txt`
        * Explore the data in Kibana with the NetFlow Dashboard and/or the `netflow` index in the Discover application
    * Use the time frame `2012-04-02` to `2012-04-07` to examine this data.

## Credits and Special Thanks

This project continues in part due to the amazing support from a range of people from the security industry.  The valuable and vital contributions from those who have committed content, filed issues, and submitted pull requests are reflected in the GitHub interface for those respective functions.  In addition, the support from others is just as critical, including generating and/or providing sample data to test new features, documentation inputs, and more.  This is not an exhaustive list, but the efforts of the information security community is always an important factor in the success of any open source project.

* Derek B: Cisco ASA parsing/debugging and sample data
* Barry A: Sample data and troubleshooting
* Ryan Johnson: Testing
* Matt Bromiley: Testing
* Mike Pilkington: Testing
* Mark Hallman: Testing
* David Szili: Testing and troubleshooting
* Pierre Lidome: Microsoft 365 assistance, test data, and overall testing of the cloud data parsers
* Josh Lemon: GCP assistance
* David Cowen: AWS assistance
* Megan Roddie: Testing
* Bedang Sen: Documentation regarding building new parsers
* Tony Knutson: Sample data for the KAPE, Snare, and Plaso parsers; Overall testing

## Administrative and Legal Notes

* This virtual appliance is provided "as is" with no express or implied warranty for accuracy or accessibility.  No support for the functionality the VM provides is offered outside of this document.
* This virtual appliance includes GeoLite2 data created by MaxMind, available from <https://www.maxmind.com> and subject to the [GeoLite2 EULA](https://www.maxmind.com/en/geolite2/eula).  The included GeoIP database files are from December 17, 2019 and are covered by the previous MaxMind license that permitted redistribution of these files without collecting user contact information.  Installation of updated GeoIP databases should be accomplished by the included `/usr/local/sbin/geoip_bootstrap.sh` script.  This script also optionally enables scheduled automatic updates to the databases for Internet-connected systems.  [You can learn more about the GeoLite2 databases, as well as sign up for a free MaxMind account by clicking here](https://dev.maxmind.com/geoip/geoip2/geolite2/).
* SOF-ELK® is a registered trademark of Lewes Technology Consulting, LLC.  Content is copyrighted by its respective contributors.  SOF-ELK logo is a wholly owned property of Lewes Technology Consulting, LLC and is used by permission.
