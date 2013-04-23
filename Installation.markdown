h2. Contents

* "Prerequisites":#Prerequisites

h2(#Prerequisites). Prerequisites

The proof-of-concept implementation runs as a java web application on a linux server. The following instructions are intended for use on an Amazon AWS EC2 instance running an Amazon 64bit Linux AMI. They should be easy to adapt to other Linux installations. Installation on Windows servers is not supported.

The implementation requires the following components which will be installed as part of the process:

* *Java 1.7* - Openjdk java 1.7.0 will be installed
* *Apache Tomcat 7* - adaptation to other java application servers is possible
* *nginx*

h2(#awsprepare). Prepare an EC2 instance

Detailed instructions for EC2 allocation are out of scope for this guide. Key points to note are:

* Recommended instance sizes are m1.medium or m1.large.
* Ensure security rules for SSH, HTTP and HTTPS are enabled, for example by creating a WebAccess security group.
* Install Amazon 64bit Linux AMI:
    * For m1.large  - amzn-ami-pv-2012.09.1.x86_64-ebs (ami-3c5f5748)	
    * For m1.medium - amzn-ami-pv-2013.03.0.x86_64-ebs (ami-44939930)

h2(#ebsprepare). Optionally configure an EBS store for holding registry contents

The registry implementation places all of the stored data and indexes in a single place in the file system, outside of the web application itself (`/var/local/registry`). Installers may wish to host this area on a Elastic Block Store to simplify backup and migration to other instances.

If this is required then allocate an EBS volume and attach it to the EC2 instance. If this volume is attached at `/dev/xvdf` then prepare it with something like:

bc.    sudo mkfs.ext4 /dev/xvdf
    sudo mkdir /mnt/ebs1
    echo '/dev/xvdf   /mnt/ebs1   ext4    noatime,nodiratime        0   0' | sudo tee -a /etc/fstab
    sudo mount /mnt/ebs1
    sudo mkdir /mnt/ebs1/registry
    sudo ln -s /mnt/ebs1/registry /var/local

# Download distribution package.
# Run installation script from distribution package.
# Configure security and any bootstrap content.

h2(#adaptation). Adapting to other platforms

what the script does
