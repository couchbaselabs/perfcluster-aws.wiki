
## Launch EC2 instance

* Launch instance with AMI: **ami-6a9ed702**
    * Instance type: m3.medium
    * Storage size: 150 GB
    * Volume type: General Purpose SSD
    * Security Group customizations
        * TCP and UDP port 514 from anywhere
        * TCP port 8000 from anywhere
        * TCP port 9997 from anywhere
