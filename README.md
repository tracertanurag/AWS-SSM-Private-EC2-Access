# AWS-SSM-Private-EC2-Access
Access private EC2 instances securely using AWS Systems Manager, VPC Interface Endpoints, AWS CLI and Session Manager Plugin without a public IP, NAT Gateway or Bastion Host.

# AWS Systems Manager Session Manager – Access a Private EC2 Instance Without a Public IP

## 1. Project overview

This hands-on project demonstrates how to connect from a Windows computer to an Amazon Linux EC2 instance in a private subnet using **AWS Systems Manager (SSM) Session Manager** and the AWS CLI.

The EC2 instance has no public IP address. Its SSM Agent communicates with Systems Manager through VPC interface endpoints (AWS PrivateLink). On the Windows computer, AWS CLI and the Session Manager Plugin are used to start an interactive terminal session.

**Result:** A terminal session was successfully opened to the private EC2 instance from Windows CMD. The final screenshot shows the session prompt, the EC2 private IP address, the Linux user, and the hostname.

## 2. What this project demonstrates

- Creating and checking VPC interface endpoints for Systems Manager.
- Enabling VPC DNS resolution and DNS hostnames.
- Attaching an IAM role to an EC2 instance.
- Understanding the difference between the EC2 instance role and the human operator's IAM permissions.
- Installing AWS CLI and Session Manager Plugin on Windows.
- Authenticating the AWS CLI and starting an SSM session.
- Troubleshooting a missing Session Manager Plugin command and Windows PATH configuration.

## 3. Architecture and traffic flow


                         INTERNET
                            |
                            |
                   WINDOWS COMPUTER
                AWS CLI + Session Manager
                       Plugin
                            |
                            |
                  AWS SYSTEMS MANAGER
                      StartSession
                            |
                            |
       +-------------------------------------------+
       |                                           |
       |                 VPC_test                  |
       |            CIDR: 192.168.0.0/20           |
       |                                           |
       |       +-----------------------------+     |
       |       |                             |     |
       |       |       subnet_private        |     |
       |       |                             |     |
       |       |   AZ: ap-south-1a           |     |
       |       |   CIDR: 192.168.0.0/28      |     |
       |       |                             |     |
       |       |     +----------------+      |     |
       |       |     |  Private EC2   |      |     |
       |       |     |  Amazon Linux  |      |     |
       |       |     |  SSM Agent     |      |     |
       |       |     |  No Public IP  |      |     |
       |       |     +----------------+      |     |
       |       |              |              |     |
       |       |          HTTPS 443          |     |
       |       |              |              |     |
       |       |     +----------------+      |     |
       |       |     | SSM Endpoint   |      |     |
       |       |     +----------------+      |     |
       |       |              |              |     |
       |       |     +----------------+      |     |
       |       |     | SSMMessages    |      |     |
       |       |     | Endpoint       |      |     |
       |       |     +----------------+      |     |
       |       |              |              |     |
       |       |     +----------------+      |     |
       |       |     | EC2Messages    |      |     |
       |       |     | Endpoint       |      |     |
       |       |     +----------------+      |     |
       |       |                             |     |
       |       +-----------------------------+     |
       |                                           |
       +-------------------------------------------+

```text
Windows computer
  |  AWS CLI + Session Manager Plugin
  |  IAM user / federated AWS credentials
  v
AWS Systems Manager StartSession API
  |
  |  Session Manager control/data channels
  v
VPC interface endpoints (AWS PrivateLink)
  |-- com.amazonaws.ap-south-1.ssm
  |-- com.amazonaws.ap-south-1.ssmmessages
  |-- com.amazonaws.ap-south-1.ec2messages (where supported)
  |
  v
Private EC2 instance
  Amazon Linux 2023 / SSM Agent
```

The Windows computer does not connect directly to the EC2 private IP. The AWS CLI calls the Systems Manager API, while the EC2 SSM Agent maintains communication with Systems Manager through the VPC endpoints.

**Network note:** The private EC2 instance needs outbound HTTPS (TCP 443) connectivity to the interface endpoint network interfaces. The endpoint security group must allow inbound TCP 443 from the EC2 security group. Security groups are stateful, so response traffic for an allowed connection is automatically permitted. A security group with no egress rules does not permit new outbound connections.

## 4. Lab environment

| Item | Value / observation |
|---|---|
| AWS Region | `ap-south-1` (Mumbai) |
| VPC name | `my-vpc-test` |
| Private subnet name | `my-subnet-private` |
| EC2 operating system | Amazon Linux 2023 |
| EC2 public IP | Disabled / not used |
| EC2 IAM role | `EC2-SSM-Role` |
| EC2 role policy | `AmazonSSMManagedInstanceCore` |
| Endpoint type | Interface |
| Endpoint private DNS | Enabled |
| Protocol | HTTPS (TCP 443) |
| EC2 private IP shown in successful session | `192.168.0.25` |
| SSM endpoint private IP shown in subnet view | `192.168.0.28` |

The instance ID changed during the lab because an earlier instance was deleted and a new one was launched. Use the current instance ID from your own EC2 console when repeating the commands.

## 5. Create the EC2 IAM role

The EC2 instance needs an IAM role so the SSM Agent can register with and communicate with Systems Manager.

1. Open **IAM → Roles → Create role**.
2. Choose **AWS service** and select **EC2** as the trusted entity/use case.
3. Attach the AWS-managed policy `AmazonSSMManagedInstanceCore`.
4. Name the role `EC2-SSM-Role` and create it.
5. Open **EC2 → Instances**, select the instance, then choose **Actions → Security → Modify IAM role**.
6. Attach `EC2-SSM-Role`.

The screenshot below confirms that `EC2-SSM-Role` was attached to the instance. The role must also contain `AmazonSSMManagedInstanceCore`; attaching the role name alone is not sufficient if the policy is missing.
![IAM role] <img width="1880" height="715" alt="Screenshot 2026-12-13 182907" src="https://github.com/user-attachments/assets/535b4e28-065a-4079-a75e-b208c561659d" />


![EC2 IAM role attached](images/09-ec2-iam-role-attached.webp)

### Verify the role permissions

Open **IAM → Roles → `EC2-SSM-Role` → Permissions** and confirm that the AWS-managed policy `AmazonSSMManagedInstanceCore` is attached.

![EC2-SSM-Role permissions tab showing AmazonSSMManagedInstanceCore](images/22-ec2-ssm-role-permissions.png)

### Verify the trust relationship

Open the **Trust relationships** tab of `EC2-SSM-Role`. The trust policy must allow the EC2 service to assume the role. Creating the role with **AWS service → EC2** generates this automatically.

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Principal": {
                "Service": "ec2.amazonaws.com"
            },
            "Action": "sts:AssumeRole"
        }
    ]
}
```

![EC2-SSM-Role trust relationship allowing ec2.amazonaws.com](images/23-ec2-ssm-role-trust-relationship.png)

Without this trust policy, EC2 cannot assume the role, and the instance will not register with Systems Manager even if the permissions policy is correct.

### EC2 role versus operator permissions

These are separate permissions:

- **EC2 instance role:** `AmazonSSMManagedInstanceCore` allows the instance's SSM Agent to communicate with Systems Manager.
- **Operator IAM user/role:** needs permission to call `ssm:StartSession` and the related actions required by the chosen workflow.

Do not use `AmazonSSMManagedInstanceCore` as a substitute for the operator's `ssm:StartSession` permission. For production, grant the operator access only to approved instances and session documents, rather than using unrestricted `Resource: "*"` permissions.

### Example operator IAM policy

The IAM user or role used on the Windows computer (the one running `aws ssm start-session`) needs its own permissions. In **IAM → Policies → Create policy**, choose the **JSON** tab in the policy editor and paste:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "ssm:StartSession",
                "ssm:TerminateSession",
                "ssm:ResumeSession",
                "ssm:DescribeSessions",
                "ssm:DescribeInstanceInformation",
                "ssm:GetConnectionStatus"
            ],
            "Resource": "*"
        },
        {
            "Effect": "Allow",
            "Action": [
                "ec2:DescribeInstances"
            ],
            "Resource": "*"
        }
    ]
}
```

Attach this policy to the operator IAM user (or role). It is **not** attached to `EC2-SSM-Role`.

![Operator IAM policy JSON in the policy editor](images/24-operator-ssm-policy-json.png)

| Action | Purpose |
|---|---|
| `ssm:StartSession` | Start a Session Manager session. |
| `ssm:TerminateSession` | End a session. |
| `ssm:ResumeSession` | Reconnect to a session that was disconnected. |
| `ssm:DescribeSessions` | List active and past sessions. |
| `ssm:DescribeInstanceInformation` | List managed nodes and their ping status. |
| `ssm:GetConnectionStatus` | Check whether a managed node is connected to Systems Manager. |
| `ec2:DescribeInstances` | Look up instance details such as instance IDs. |

**Lab policy scope:** `"Resource": "*"` was used for simplicity in this lab. For production, restrict `ssm:StartSession` to specific instance ARNs or tags and to approved session documents.

## 6. Enable VPC DNS settings

1. Open **VPC → Your VPCs**.
2. Select `my-vpc-test`.
3. Choose **Actions → Edit VPC settings**.
4. Enable both **DNS resolution** and **DNS hostnames**.
5. Save the changes.

Both settings were enabled in the lab:

![VPC DNS settings](images/02-vpc-dns-settings.webp)

## 7. Configure security groups

Use separate security groups to make the traffic direction clear.

### EC2 security group (`EC2-SG`)

- No inbound SSH rule is required for Session Manager.
- Allow outbound HTTPS TCP 443 to the endpoint security group (or to the endpoint ENI addresses, if using tightly scoped IP-based rules).

### Endpoint security group (`SSM-Endpoint-SG`)

- Allow inbound HTTPS TCP 443 from `EC2-SG`.
- No additional outbound rule is required merely for response traffic because security groups are stateful. Any other endpoint-initiated traffic would need its own egress rule.

During this lab, the screenshots show the endpoint security group with an inbound HTTPS rule from `0.0.0.0/0`, and the same security group was visible on the EC2 instance. This was the observed troubleshooting configuration, not the recommended production configuration. For a cleaner and safer setup, use separate security groups and restrict endpoint inbound TCP 443 to the EC2 security group.

Endpoint security group inbound rule as observed:

![Endpoint security group inbound rule](images/06-endpoint-security-group-inbound.webp)

Endpoint security group outbound view as observed:

![Endpoint security group outbound rules](images/07-endpoint-security-group-outbound.webp)

EC2 security group view as observed during troubleshooting:

![EC2 security group rules](images/08-ec2-security-group-rules.webp)

## 8. Create the VPC interface endpoints

Open **VPC → Endpoints → Create endpoint**. For each endpoint:

1. Choose **AWS services**.
2. Select the service name for the current Region (`ap-south-1`).
3. Choose **Interface** as the endpoint type.
4. Select `my-vpc-test`.
5. Select the private subnet (or subnets in multiple Availability Zones for higher availability).
6. Attach `SSM-Endpoint-SG`.
7. Enable **Private DNS**.
8. Create the endpoint and wait for status **Available**.

Create the following endpoints:

| Name tag | Service name | Purpose |
|---|---|---|
| `SSM-Endpoint` | `com.amazonaws.ap-south-1.ssm` | Systems Manager API endpoint |
| `SSM-Messages-Endpoint` | `com.amazonaws.ap-south-1.ssmmessages` | Session Manager messaging/data channel |
| `EC2-Messages-Endpoint` | `com.amazonaws.ap-south-1.ec2messages` | SSM Agent messaging in Regions where supported |

<img width="1835" height="860" alt="image" src="https://github.com/user-attachments/assets/0efbe6ea-927c-444a-b2dc-d91d3168ea90" />


`ec2messages` is not available in every AWS Region. Check current regional support and the Systems Manager documentation. In Regions where it is unavailable, the `ssmmessages` endpoint is the relevant Session Manager messaging endpoint.

### Endpoint list

All three endpoints were shown as **Available** in the lab:

![VPC endpoints available](images/03-vpc-endpoints-available.webp)

### SSM endpoint subnet association

The SSM endpoint was associated with the private subnet. The screenshot shows the endpoint network interface private IPv4 address `192.168.0.28`.

![SSM endpoint subnet](images/04-ssm-endpoint-subnet.webp)

### SSM endpoint details and Private DNS

The SSM endpoint details showed:

- Endpoint type: Interface
- Status: Available
- Service: `com.amazonaws.ap-south-1.ssm`
- Private DNS names enabled: Yes

![SSM endpoint details and Private DNS](images/05-ssm-endpoint-details-private-dns.webp)

## 9. Launch the private EC2 instance

Launch an Amazon Linux 2023 EC2 instance with these settings:

1. Select the same VPC that contains the endpoints.
2. Select the private subnet where endpoint connectivity is available.
3. Disable auto-assign public IP.
4. Attach `EC2-SSM-Role` with `AmazonSSMManagedInstanceCore`.
5. Attach the EC2 security group configured for outbound HTTPS to the endpoint security group.
6. Launch the instance.

(https://github.com/tracertanurag/AWS-SSM-Private-EC2-Access/blob/72e3dc3ece0be2cddcc4b238bc7a94c7592364f5/images/instance-summary-redacted.webp)


The instance needs a running SSM Agent. Amazon Linux 2023 includes the SSM Agent in the standard AMI; verify its status if the node does not register.

## 10. Verify the managed node in Systems Manager

Open **Systems Manager → Fleet Manager → Managed nodes**. Wait for the instance to appear and for its ping status to show **Online**.

The lab screenshot showed:

- Node state: Running
- Platform: Linux / Amazon Linux
- Ping status: Online
- SSM Agent version: `3.3.5828.0`

![Fleet Manager managed node online](images/10-fleet-manager-node-online.webp)

An Online ping status confirms that the SSM Agent is communicating with Systems Manager. It does not by itself grant the operator permission to start a session; the operator still needs the appropriate IAM permissions.

## 11. Install and configure AWS CLI on Windows

### Install AWS CLI

Download and install AWS CLI for Windows:

<https://awscli.amazonaws.com/AWSCLIV2.msi>

Open a new CMD window and verify:

```cmd
aws --version
```

### Create/configure credentials

For this lab, an IAM user access key was used for CLI authentication. In IAM, open the user → **Security credentials → Access keys → Create access key**, and select the CLI use case when prompted.

Then run:

```cmd
aws configure
```

Enter your own values:

```text
AWS Access Key ID: YOUR_ACCESS_KEY_ID
AWS Secret Access Key: YOUR_SECRET_ACCESS_KEY
Default region name: ap-south-1
Default output format: json
```

The screenshot shows the AWS CLI configuration prompts and the CLI use-case selection:

![AWS CLI configuration prompts](images/11-aws-cli-config-prompts.webp)

![IAM access key use case](images/12-iam-access-key-use-case.webp)

**Credential safety:** Never paste access keys or secret keys into this README, screenshots, source control, or chat. Do not commit the local `.aws/credentials` file. For production, prefer temporary credentials through IAM Identity Center or another federation method instead of long-lived IAM user keys.

### Verify the CLI identity

Run:

```cmd
aws sts get-caller-identity
```

This returns the AWS account and the identity currently used by the CLI. The lab authenticated as an IAM user named `batman`.

![AWS CLI identity verification]("images/13-cli-identity-and-empty-node-list-redacted.png")

The empty SSM list in this screenshot occurred after the earlier EC2 instance had been deleted. It was expected at that point; a newly launched instance later appeared Online.

## 12. Install the Session Manager Plugin on Windows

AWS CLI needs the Session Manager Plugin to create an interactive terminal session.

Follow the official AWS instructions:

<https://docs.aws.amazon.com/systems-manager/latest/userguide/install-plugin-windows.html>

1. Download the Windows installer from AWS.
2. Run `SessionManagerPluginSetup.exe`.
3. Complete the installation.
4. Close existing CMD windows and open a new one.

The installer reported successful completion:

![Session Manager Plugin installation completed](images/15-session-manager-plugin-installed.webp)

## 13. Troubleshoot the Windows PATH

During this lab, the plugin installer completed, but CMD initially could not recognize `session-manager-plugin`.

The error was:

```text
'session-manager-plugin' is not recognized as an internal or external command,
operable program or batch file.
```

![Plugin command not recognized](images/16-plugin-command-not-recognized.webp)

### Check the installation directory

Run:

```cmd
dir "C:\Program Files\Amazon\SessionManagerPlugin\bin"
```

The executable was present:

```text
session-manager-plugin.exe
```

![Plugin executable present in installation directory](images/19-plugin-executable-present.webp)

### Run the executable directly

```cmd
"C:\Program Files\Amazon\SessionManagerPlugin\bin\session-manager-plugin.exe"
```

The executable printed the successful installation message:

![Plugin executable runs directly](images/20-plugin-runs-directly.png)

### Add the directory to PATH

Add this directory to the Windows user or system `Path` variable:

```text
C:\Program Files\Amazon\SessionManagerPlugin\bin
```

The PATH entry was visible in Windows Environment Variables:

![Windows PATH entry](images/17-windows-path-entry.png)

If the command still is not found, close all CMD windows and open a new one. To test immediately in the current CMD window, run:

```cmd
set PATH=%PATH%;C:\Program Files\Amazon\SessionManagerPlugin\bin
```

Then verify:

```cmd
where session-manager-plugin
```

The `where` command initially did not find the executable because the current CMD session had not picked up a usable PATH entry:

![Plugin not found by where command](images/18-plugin-not-found-by-where.webp)

The installer completion screen and the direct executable test confirmed that the plugin itself was installed. The remaining issue was command discovery through PATH.

## 14. Verify SSM registration using AWS CLI

Run:

```cmd
aws ssm describe-instance-information --region ap-south-1
```

Find the new instance ID and confirm:

```text
PingStatus: Online
```

The lab's new instance appeared as Online with private IP `192.168.0.25` and SSM Agent version `3.3.5828.0`.

![New instance online and initial plugin error](images/14-new-instance-online-plugin-missing.webp)

## 15. Start a Session Manager session from Windows CMD

Use the current EC2 instance ID from your account:

```cmd
aws ssm start-session --target YOUR_INSTANCE_ID --region ap-south-1
```

Example from the completed lab (the instance ID is specific to that lab run):

```cmd
aws ssm start-session --target i-034d8bf825adf1ab6 --region ap-south-1
```

Expected output resembles:

```text
Starting session with SessionId: ...
sh-5.2$
```

The final screenshot confirms that the session started successfully. Commands were run inside the remote EC2 shell:

```bash
ip a
whoami
hostname
```

Observed results included:

- Private IPv4 address: `192.168.0.25`
- Session user: `ssm-user`
- Hostname: `ip-192-168-0-25.ap-south-1.compute.internal`

![Successful Session Manager connection and Linux commands](images/21-successful-session-and-linux-commands.webp)

To end the session:

```bash
exit
```

To reconnect, run `aws ssm start-session` again with the current instance ID.

## 16. Troubleshooting reference

| Symptom | Checks |
|---|---|
| Instance does not appear in Fleet Manager | Confirm instance role, `AmazonSSMManagedInstanceCore`, SSM Agent, DNS, route and endpoint connectivity. |
| Ping status is Offline | Check the SSM Agent service, IAM role, endpoint status, private DNS and security group rules. |
| Instance role does not work / node never registers | Check the role's **Trust relationships** tab: `ec2.amazonaws.com` must be allowed to call `sts:AssumeRole`. |
| `AccessDeniedException` on `start-session` | Check the operator's IAM permissions for `ssm:StartSession` and required session actions/resources. |
| `SessionManagerPlugin is not found` | Install the plugin and verify the executable directory is in PATH. |
| `session-manager-plugin` is not recognized | Open a new CMD window, check PATH, or run the executable by its full path. |
| Session fails after StartSession | Check `ssmmessages` endpoint availability, endpoint security group inbound TCP 443, and EC2 outbound TCP 443. |
| DNS names do not resolve privately | Check VPC DNS resolution, DNS hostnames, and endpoint Private DNS. |
| `describe-instance-information` returns an empty list | Confirm the correct account and Region, and that the instance has registered and has not been deleted. |

## 17. Key learnings

1. Session Manager can provide shell access without inbound SSH.
2. The EC2 instance role and the operator's IAM permissions have different purposes.
3. Interface endpoints provide private connectivity from the VPC to supported AWS services.
4. Private DNS lets standard regional service names resolve through the interface endpoints.
5. The EC2 instance initiates the SSM communication path over HTTPS TCP 443.
6. AWS CLI and Session Manager Plugin are separate Windows components.
7. The Windows CLI identity can be verified with `aws sts get-caller-identity`.
8. The managed node can be checked with `aws ssm describe-instance-information`.

## 18. Official AWS documentation

- [AWS Systems Manager Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html)
- [Create VPC endpoints for Systems Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/setup-create-vpc.html)
- [Install Session Manager Plugin on Windows](https://docs.aws.amazon.com/systems-manager/latest/userguide/install-plugin-windows.html)
- [Start a session using the AWS CLI](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-working-with-sessions-start.html)
- [AmazonSSMManagedInstanceCore managed policy](https://docs.aws.amazon.com/aws-managed-policy/latest/reference/AmazonSSMManagedInstanceCore.html)

---

**Project status: Successfully completed.**

**Region:** Asia Pacific (Mumbai) – `ap-south-1`  
**Platform:** Windows CMD → AWS Systems Manager Session Manager → Private Amazon Linux EC2

