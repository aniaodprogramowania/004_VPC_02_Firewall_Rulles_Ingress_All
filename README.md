# Google Cloud VPC Firewall Rules - Target as All Instances

## Step-01: Introduction
In this guide, we will learn:
- Create a **Firewall Ingress Rule** with Target as **All Instances in the network**
- Understand how firewall rules control access to VM instances
- Test connectivity before and after applying firewall rules

**Why are we doing this?**  
Firewall rules are essential for controlling network traffic to your VM instances. By default, GCP blocks most incoming traffic for security. We need to explicitly allow traffic (like HTTP on port 80) to make our web applications accessible from the internet.

---

## Step-02: Create VM Instance

**What we do:**
```bash
# Set Project 
gcloud config set project ania-levelup

# Create VM in mysubnet1 with startup-script nginx-vpc.sh
cd 02-VPC-Firewall-Rules-Ingress-All
gcloud compute instances create myvm1-allinstances \
    --zone=us-central1-a \
    --machine-type=e2-micro \
    --network-interface=subnet=mysubnet1 \
    --metadata-from-file=startup-script=nginx-vpc.sh

# Important Note: Upload nginx-vpc.sh to Google Cloud shell if running gcloud commands on cloud shell

# List Compute Instances (Optional)
gcloud compute instances list   

# Describe Compute Instance to view Network configuration (Optional)
gcloud compute instances describe myvm1-allinstances --zone=us-central1-a
```

**Verify Application Deployment:**
1. Verify if Compute Instance deployed in vpc2-custom network, in mysubnet1
2. Verify VM Instance Internal IP Address
3. Verify VM Instance External IP Address
4. Perform curl and telnet tests:
```bash
telnet EXTERNAL_IP 80
curl EXTERNAL_IP
```
5. Access Application via browser:
```
http://<EXTERNAL-IP>
```

**Expected Observation:**
- Connection should **FAIL** because there is no firewall rule allowing port 80 in VPC Firewall Rules
- This demonstrates the default-deny behavior of GCP firewalls

**Why are we doing this?**  
We create a VM instance with nginx web server installed via startup script. By testing connectivity before creating firewall rules, we can clearly see how firewall rules affect network access. The startup script automates nginx installation, making the VM ready to serve web traffic once we open port 80.

---

## Step-03: Create Ingress Firewall Rule

**What we do:**

**Option 1: Using Web Console**
- Go to VPC Networks → vpc2-custom → FIREWALLS → ADD FIREWALL RULE
- **Name:** fw-ingress-80-allinstances
- **Description:** Allow inbound port 80 for all instances in a network
- **Network:** vpc2-custom
- **Priority:** 1000
- **Direction of traffic:** Ingress
- **Action on match:** Allow
- **Targets:** All instances in the network
- **Source filter:** IPv4 ranges
- **Source IPv4 range:** 0.0.0.0/0
- **Second source filter:** None
- **Destination filter:** None
- **Protocols and ports:** Specified protocols and ports
- **TCP:** 80
- Click on **CREATE**

**Option 2: Using CLI**
```bash
# Create ingress firewall rule allowing port 80 for all instances
gcloud compute firewall-rules create fw-ingress-80-allinstances \
    --project=ania-levelupm \
    --description="Allow inbound port 80 for all instances in a network" \
    --direction=INGRESS \
    --priority=1000 \
    --network=vpc2-custom \
    --action=ALLOW \
    --rules=tcp:80 \
    --source-ranges=0.0.0.0/0

# Verify firewall rule creation
gcloud compute firewall-rules list --filter="network:vpc2-custom"
gcloud compute firewall-rules describe fw-ingress-80-allinstances
```

**Why are we doing this?**  
This firewall rule allows incoming (ingress) HTTP traffic on port 80 from any source (0.0.0.0/0) to all instances in the vpc2-custom network. Key concepts:
- **Ingress**: Traffic coming INTO your VMs from external sources
- **Target: All instances**: This rule applies to every VM in the vpc2-custom network
- **Source: 0.0.0.0/0**: Allows traffic from any IP address (the entire internet)
- **Protocol: TCP:80**: Specifically allows HTTP web traffic
- **Priority: 1000**: Lower numbers have higher priority; 1000 is standard for most rules

---

## Step-04: Access Application Deployed in VM

**What we do:**
```bash
# List Compute Instances
gcloud compute instances list   

# Get External IP of the instance
gcloud compute instances describe myvm1-allinstances \
    --zone=us-central1-a \
    --format='get(networkInterfaces[0].accessConfigs[0].natIP)'
```

**Verify Application Access:**
1. Perform curl and telnet tests:
```bash
telnet EXTERNAL_IP 80
curl EXTERNAL_IP
```
2. Access Application via browser:
```
http://<EXTERNAL-IP>
```

**Expected Observation:**
- Connection should **SUCCEED** - application should be accessible
- You should see the nginx welcome page or your custom web content
- The telnet command should connect successfully
- The curl command should return HTML content

**Why are we doing this?**  
This step verifies that the firewall rule is working correctly. By comparing the results from Step-02 (connection failed) and Step-04 (connection succeeded), you can clearly see the impact of firewall rules on network access. This demonstrates how firewall rules control traffic flow in GCP.

---

## Step-05: Clean Up Resources

**What we do:**
```bash
# Delete firewall rule
gcloud compute firewall-rules delete fw-ingress-80-allinstances --quiet

# List and Delete Compute Instance
gcloud compute instances list 
gcloud compute instances delete myvm1-allinstances \
    --zone=us-central1-a \
    --delete-disks=all \
    --quiet

# Verify cleanup
gcloud compute firewall-rules list --filter="network:vpc2-custom"
gcloud compute instances list
```

**Why are we doing this?**  
Cleaning up resources prevents unnecessary costs:
- VM instances charge by the hour while running
- Persistent disks charge for storage even when VMs are stopped
- Removing unused firewall rules keeps your security configuration clean and manageable

The `--quiet` flag automatically answers "yes" to confirmation prompts, making cleanup faster.

---

## Summary

In this tutorial, you learned:
- **Default Firewall Behavior**: GCP blocks most incoming traffic by default (default-deny)
- **Ingress Firewall Rules**: Control incoming traffic to your VM instances
- **Target: All Instances**: How to apply firewall rules to all VMs in a network
- **Source Ranges**: Using 0.0.0.0/0 allows traffic from anywhere on the internet
- **Testing Methodology**: Verify connectivity before and after applying firewall rules to understand their impact

**Key Takeaways:**
- Firewall rules are essential for making services accessible
- "All instances" target is simple but applies broadly - use with caution in production
- Always test connectivity to verify firewall rules work as expected
- Clean up resources to avoid unnecessary charges

**Security Note:** Using source range 0.0.0.0/0 allows access from the entire internet. In production, consider:
- Restricting source IPs to specific ranges (e.g., your office, VPN, or CDN)
- Using network tags for more granular control
- Implementing additional security layers (authentication, rate limiting, etc.)
