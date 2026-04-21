1. VPC Networking: Design and configure a Custom Mode VPC by creating subnets in us-central1 and asia- east1 regions to support multi- region networking. (3)
Activity 3: Essential Google Cloud Infrastructure: Foundation
Lab: VPC Networking

Step 1: Open VPC Network Section
*Go to Google Cloud Console
*Navigate: Navigation Menu → VPC Network → VPC networks

Step 2: Create Custom Mode VPC
*Click Create VPC Network
*Fill details:
         Name: custom-vpc
         Subnet creation mode: ✅ Select Custom
         Routing mode: Choose Global (important for multi-region communication)
         
Step 3: Create Subnet in us-central1
Scroll to Subnets section:

*Click Add subnet
*Enter:
        Name: subnet-us
        Region: us-central1
        IP range: 10.0.1.0/24
*Click Done

Step 4: Create Subnet in asia-east1
*Click Add subnet again
*Enter:
        Name: subnet-asia
        Region: asia-east1
        IP range: 10.0.2.0/24
*Click Done

Step 5: Configure Firewall Rules (Important)Without this, instances won’t communicate.
*Go to: VPC Network → Firewall
*Click Create Firewall Rule
Rule 1: Allow Internal Traffic
        Name: allow-internal
        Network: custom-vpc
        Targets: All instances
        Source IP ranges: 10.0.0.0/16
        Protocols: Allow all (or TCP/ICMP)
Rule 2: Allow SSH
        Name: allow-ssh
        Source IP: 0.0.0.0/0
        Protocols: TCP:22
        
Step 6: Create VM in us-central1
*Go to: Compute Engine → VM instances → Create Instance
*Configure:
        Name: vm-us
        Region: us-central1
        Subnet: subnet-us
        Click Create
        
Step 7: Create VM in asia-east1
*Create another VM:
        Name: vm-asia
        Region: asia-east1
        Subnet: subnet-asia
Step 8: Test Multi-Region Connectivity
*SSH into vm-us
*Run:ping <internal-ip-of-vm-asia>
✅ If successful → your multi-region VPC is working
