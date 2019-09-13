
### What you'll learn in this workshop:
* What is Oracle Cloud Infrastructure (OCI)?
* What is LoRaWAN?
* How can you set up LoRaWAN quickly on OCI?

### What you need
* A laptop with a browser and an SSH client (like [PuTTY](https://the.earth.li/~sgtatham/putty/latest/w64/putty.exe) on Windows or any other SSH Client will do).

### How to start
* Get your OCI credentials for this workshop from the workshop team - username/password (adbdemo01,...08)
* Login into [OCI Frankfurt](https://console.eu-frankfurt-1.oraclecloud.com/) with your provided credentials.
  Your tenant is called _oractdemeabdmautodb_. 
* Navigate to "Compute/Instances" and find your Instance that matches your user's number.
* Find the Public IP address of your particular instance and take a note. 
  For connecting with SSH to the instance please use this link - [SSH private Key](https://console.eu-frankfurt-1.oraclecloud.com/object-storage/buckets/oractdemeabdmautodb/SSH_Key) and username _opc_.
  [Key, PuTTY format](
https://objectstorage.eu-frankfurt-1.oraclecloud.com/p/F68GqtVNpeXahnG9dz8sLQ4uGLsN1cchFwfahnuLBhM/n/oractdemeabdmautodb/b/SSH_Key/o/DEMO_participant_ssh_private_key.ppk)
[Key, OpenSSH format](https://objectstorage.eu-frankfurt-1.oraclecloud.com/p/3ICLZGrQUAnP_oDRa7o-djYIwkOEAEGbAIZeZlKxYUo/n/oractdemeabdmautodb/b/SSH_Key/o/id_rsa.pem)
* After login you'll be the _opc_ user on the instance and all required config has already been done for you. 
  Please navigate to /home/opc/terraform/scripts
  `cd /home/opc/terraform/scripts`

### Infrastructure as Code: executing Terraform
* Executing Terraform usually includes three different steps:
  1. `terraform plan`
  2. `terraform apply`
  3. `terraform destroy` (if you don't like what you've built..)

Before we can run anything with Terraform we need to set the variables required for a successful run:
`. env-vars_FRA`

Afterwards please run step 1 - _terraform plan_, followed by step 2 - _terraform apply_

The deployment should start now and leave you with three provisioned instances:
 1. a LoRaWAN server, which is also running the MQTT broker based on Mosquitto
 2. a LoRaWAN Application instance which acts as a client consuming data from the MQTT broker on the LoRaWAN server
 3. a fully managed Oracle Autonomous Datawarehouse (ADW) which can be used for gathering and analysing the data coming from the gateways 

_After successful deployment Terraform will output required information about the IP addresses used to login to the provisioned instances.
Please use the SSH Key provided in the "ssh" subdirectory of the Terraform directory. Or simply the above link to the SSH key._