
# Assignment 01: Domain Controller Setup

## 1. Server Configuration

Describe the initial Windows Server 2022 configuration.

- Operating System: Windows Server 2022
- Hypervisor: VMware Workstation
- Server Hostname: [Your hostname]
- Domain Name: [Your domain name]
- IPv4 Address: [Your server IP]

## 2. Implementation

### Step 1: Install Active Directory Domain Services

Explain how you installed the AD DS role through Server Manager.

**Screenshot:**

![AD DS Installation](Screenshots/01-ADDS-Installation.png)

### Step 2: Promote the Server to a Domain Controller

Explain the steps taken to promote the server and configure the new domain.

**Screenshot:**

![Domain Controller Promotion](Screenshots/02-Domain-Controller-Promotion.png)

### Step 3: Verify Active Directory

Explain how you verified that the domain was successfully created using Active Directory Users and Computers.

**Screenshot:**

![Active Directory Users and Computers](Screenshots/03-Active-Directory.png)

## 3. Verification and Testing

Document the commands used to verify the Domain Controller.

### DCDIAG

```cmd
dcdiag
```

**Results:**

[Describe the results of the diagnostic tests.]

**Screenshot:**

![DCDIAG Results](Screenshots/04-DCDIAG.png)

### SYSVOL and NETLOGON

```cmd
net share
```

**Results:**

[Describe whether both shares are available.]

**Screenshot:**

![Network Shares](Screenshots/05-Network-Shares.png)

## 4. Conclusion

[Summarize what you accomplished and what you learned from this assignment.]
