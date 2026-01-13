# Day 2 – DVWA Deployment (LXC + Docker)

## Objective
Deploy a deliberately vulnerable web application (DVWA) inside the homelab,
hosted on an isolated network behind a pfSense firewall, and verify controlled
access from the attacker machine (Kali Linux).

---

## Lab Context
- **Hypervisor:** Proxmox VE
- **Firewall:** pfSense CE
- **Attacker Machine:** Kali Linux (vmbr1)
- **Target:** DVWA running inside an LXC container
- **Network:** Isolated LAN (192.168.100.0/24)

---

## Target Design Decision

### Why LXC instead of a VM
DVWA is an application-layer target. A full virtual machine is unnecessary and
resource-heavy for this use case.

**Reasons for choosing LXC:**
- Lower RAM and CPU overhead
- Faster deployment and teardown
- Easier reset after exploitation
- Mirrors real-world containerized application deployments

**Decision:** Use an Ubuntu LXC container with Docker to host DVWA.

---

## LXC Container Configuration

- **Hostname:** dvwa
- **OS Template:** Ubuntu 22.04 (standard)
- **CPU:** 1 core
- **RAM:** 512 MB
- **Swap:** 512 MB
- **Disk:** 8–10 GB
- **Network:**
  - Bridge: vmbr1
  - IPv4: DHCP
- **Initial State:** Unprivileged container

---

## DVWA Deployment Approach

DVWA was deployed using Docker inside the LXC container to:
- Simplify setup
- Avoid manual Apache/MySQL configuration
- Allow rapid redeployment after compromise

---

## Issues Encountered & Resolutions

### Issue 1 – Docker fails in unprivileged LXC

**Error observed:**
```
permission denied: open sysctl net.ipv4.ip_unprivileged_port_start
```

**Cause:**
- Docker requires kernel-level sysctl and namespace access
- Unprivileged LXC containers restrict these operations

**Resolution:**
- Converted the LXC container to a **privileged container**
- Enabled required features:
  - nesting
  - keyctl

---

### Issue 2 – AppArmor blocking Docker inside LXC

**Error observed:**
```
AppArmor enabled but docker-default profile could not be loaded
permission denied while confined
```

**Cause:**
- Docker attempts to load its own AppArmor profile
- LXC containers are already confined
- Results in AppArmor-in-AppArmor conflict

**Resolution:**
- Disabled AppArmor confinement for the container by editing:
  `/etc/pve/lxc/<CTID>.conf`

Added configuration:
```ini
lxc.apparmor.profile: unconfined
lxc.cap.drop:
```

---

## Final LXC Configuration Summary

- Privileged container
- Nesting enabled
- Keyctl enabled
- AppArmor unconfined

This configuration is acceptable because:
- Lab-only environment
- Isolated internal network
- Disposable vulnerable target
- Snapshots available for rollback

---

## DVWA Container Deployment

**Docker image used:**
```
vulnerables/web-dvwa
```

**Command executed:**
```bash
docker run -d \
  --name dvwa \
  -p 80:80 \
  vulnerables/web-dvwa
```

**Result:**
- Docker container started successfully
- DVWA web service exposed on port 80

---

## Connectivity Verification

- DVWA IP assigned via DHCP:
  ```
  192.168.100.X
  ```
- Accessed from Kali Linux:
  ```
  http://192.168.100.X
  ```

DVWA login page loaded successfully.

---

## DVWA Initialization

- Logged in using default credentials:
  - Username: admin
  - Password: password
- Initialized database via DVWA Setup page
- Set DVWA security level to **Low**

---

## Firewall Verification

From pfSense firewall logs:
- Observed HTTP traffic between:
  - Source: Kali Linux (attacker)
  - Destination: DVWA LXC container
  - Port: 80/TCP

Confirmed:
- Routing through pfSense works
- NAT is functioning
- Firewall correctly logs application traffic

---

## Snapshots Taken

- **DVWA LXC Snapshot:** `dvwa-base`
- pfSense and Kali snapshots created previously

**Purpose:**
- Safe rollback before exploitation
- Ability to repeat attacks cleanly

---

## Key Takeaways

- Docker-in-LXC typically requires privileged containers
- AppArmor commonly blocks Docker inside LXC unless explicitly disabled
- Containers are ideal for lightweight vulnerable application targets
- Network firewalls do not prevent application-layer vulnerabilities
- Proper isolation enables safe offensive security experimentation

---

## Next Planned Step (Day 3)

- Perform first controlled SQL Injection on DVWA
- Correlate attack traffic with pfSense firewall logs
- Demonstrate why application-layer vulnerabilities bypass firewalls
