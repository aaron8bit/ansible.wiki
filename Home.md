This is my list of things I would like to add (not ranked).

* Generate hosts file from launch-c2 script
* Fix top level CNAME to dynamically point to LB
* Fix NGINX config t dynamically point to app servers
* Fix demo app config to dynamically point to RDS
* Use a software VPN for management and block all Internet ssh traffic
* Convert current EIPs to generic instance public IPs
* Replace demo app with something more interesting/useful
* Create script to completely tear down site but save backup of DB
* Modify build scripts to identify DB backup and restore at build time
* Add a second NGINX server and front with an ELB
* Add NAXSI to NGINX
* Replicate RDS to an alternate Region
* Build a redundant infrastructure in an alternate Region with Route53 failover
* Replace redundant infrastructure with process to provision secondary after failure of primary
* Convert hard count of application servers in site.yml to be a simple count

This is my list of stuff I have done.

* Entire site is defined in xsite.yml file
* launch-vpc script will create new VPC from scratch, ready to receive instances
* launch-ec2 script will create all instances for three tier system, ready to receive applications
* build-site script will install and configure applications for three tier system, ready to use
* demo app is basically test code just to verify that the system is working

 