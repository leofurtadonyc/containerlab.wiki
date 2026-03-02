# Troubleshooting

This page collects common issues organized by category. Each entry includes the symptom, the most likely cause, and the resolution steps. If a problem is not covered here, check the lab-specific README and the lab chapter in this wiki, as some issues are unique to a specific topology.

---

## Environment and Prerequisites

### `clab: command not found`

Containerlab is not on your PATH. Verify the install:

```bash
which containerlab
# or
containerlab version
```

If Containerlab was installed with the shell-assisted installer (`curl ... | bash`), it typically writes the binary to `/usr/local/bin/containerlab`. If that path is not in your shell's PATH, either adjust your PATH or reinstall:

```bash
bash -c "$(curl -sL https://get.containerlab.dev)"
```

If you are on macOS and used Homebrew: `brew install containerlab`.

### Docker is not running

```
Error response from daemon: dial unix /var/run/docker.sock: connect: no such file or directory
```

Your container runtime is not started. On macOS, launch OrbStack or Docker Desktop from your Applications folder. On Linux, start the Docker daemon:

```bash
sudo systemctl start docker
sudo systemctl enable docker
```

### Permission denied on `/var/run/docker.sock`

Your user is not in the `docker` group. On Linux:

```bash
sudo usermod -aG docker $USER
newgrp docker    # Apply the group change without a full logout
```

On macOS with OrbStack, this socket permission issue does not normally occur.

---

## Lab Deployment

### `Error: cannot find image ceos:4.35.1F`

The Arista cEOS image has not been imported. Docker cannot pull it from a registry because it is not publicly available. You must import it manually:

```bash
docker import cEOS-lab-4.35.1F.tar.xz ceos:4.35.1F
```

Verify after import:

```bash
docker images | grep ceos
```

You should see a line like:
```
ceos   4.35.1F   <hash>   <timestamp>   1.2GB
```

If the image is present but with a different tag (for example, `ceos:latest` or `arista/ceos:4.35.1F`), you either need to re-tag it or update the topology file's `image:` field.

### `Error: cannot find image localhost/nokia/srsim:25.10.R2`

The Nokia SR Simulator image is missing. Unlike cEOS, Nokia SR Simulator images are distributed through Nokia's partner/customer channels. There is no public registry. Contact Nokia or your Nokia account representative to obtain the image archive, then load it:

```bash
docker load -i srsim-25.10.R2.tar
```

### `containers exit immediately after start` (Arista cEOS)

Usually means the startup config bind is pointing to a non-existent file, or there is a syntax error in the config file. Check:

```bash
docker ps -a | grep clab
# Shows recently exited containers

docker logs clab-ceos-4s4l-leaf1
# Shows what the container printed before exiting
```

A common cause is a relative path in `startup-config` that resolves differently depending on the directory from which you ran `clab deploy`. Always run `clab deploy` from the repository root or within the lab directory, and verify that the path resolves correctly.

### `containers exit immediately after start` (Nokia SR OS)

Most likely causes:
1. Missing `license.txt` — the simulator will not start at all without a valid license file.
2. Wrong license type — the license must cover the `sr-1` platform type and the MDA type configured in the topology.
3. Expired license — Nokia simulator licenses have expiry dates.

Check the container logs:
```bash
docker logs clab-nokia-sr-mpls-PE1
```

A missing or invalid license typically produces a log message indicating that the license could not be loaded or is invalid.

### Lab deploys, but management IPs are unreachable

Containerlab creates a Docker bridge network for management. If this network already exists with different settings from a previous deployment, the new deployment may not route correctly.

```bash
docker network ls | grep clab
docker network inspect clab
```

If the network exists but no containers are using it, remove it and redeploy:

```bash
docker network rm clab
clab deploy -t <topology>
```

---

## Automation Framework

### `netlab: command not found`

The `netlab-automation` package is not installed, or the virtual environment is not active:

```bash
# Activate the venv
source venv/bin/activate    # or wherever your venv is

# Verify installation
pip show netlab-automation

# If not installed:
cd automation/
pip install -e .[test]
```

### `ImportError: No module named 'netlab'`

The package is not installed in the active Python environment. Re-activate the correct virtual environment and confirm the package is present:

```bash
pip list | grep netlab
```

### `ValidationError: node 'leaf1' not found in topology`

The node name in the intent file does not match the node name in the lab. Node names in Containerlab topologies are used as-is. If the topology declares a node as `leaf1` but the intent file references `clab-ceos-4s4l-leaf1`, the lookup will fail. Use the short name exactly as it appears in the `nodes:` section of the topology YAML.

### gNMI connection refused

The automation framework connects to EOS nodes via gNMI on port 6030. If the connection is refused:

1. Confirm the node is running: `docker ps | grep leaf1`
2. Confirm gNMI is enabled in the EOS config:
   ```
   docker exec -it clab-ceos-4s4l-leaf1 Cli -c "show management api gnmi"
   ```
   The expected output should show the gNMI server running on port 6030.
3. If gNMI is not configured, add it to the startup config:
   ```
   management api gnmi
      transport grpc default
         no shutdown
   ```
4. Confirm the management IP is reachable:
   ```bash
   ping 172.20.20.x   # the node's mgmt IP
   ```

### `All checks pass, but I expect a failure.`

If you are testing a failure injection scenario and the checks still pass, verify:
1. That the change was applied to the correct container (not a different lab instance).
2. That enough time has passed for BGP convergence after the change.
3. That the check's `require_all` setting is correct — if set to `false`, the check passes as long as one node satisfies the condition.

---

## Validation Failures

### `underlay-bgp-established` fails on a leaf

The BGP session from the leaf to one or more spines is not Established. Begin diagnosis:

```bash
docker exec -it clab-ceos-4s4l-leaf1 Cli -c "show ip bgp summary"
```

Look for any session not in the `Estab` state. Common causes:
- **Idle**: The session has never been initiated or has failed. Check if the remote-as and neighbor IP match between the leaf and spine configs.
- **Active**: Leaf is trying to connect, but the spine is not responding. Check that the spine's BGP neighbor configuration includes the leaf's IP.
- **OpenSent / OpenConfirm**: Mismatch in BGP parameters (remote-as, authentication). Verify the neighbor's remote-as configuration on both sides.

### `controlplane-evpn-routes` fails

No EVPN routes are present. This typically means the EVPN sessions are not established or EVPN redistribution is not configured:

```bash
docker exec -it clab-ceos-4s4l-leaf1 Cli -c "show bgp evpn summary"
# Look for EVPN sessions to spines in Established state

docker exec -it clab-ceos-4s4l-leaf1 Cli -c "show bgp evpn"
# Should show Type-2 MAC/IP and Type-3 routes if they are populated
```

If EVPN sessions are Established but no routes are present, check whether `redistribute learned` is present under each `vlan` in the BGP config. Without it, learned MAC/IP entries are not injected into EVPN.

### `dataplane-vlan10-pings` fails

Cross-fabric ping is failing. Work through the layers:

1. Can the host reach its local anycast gateway?
   ```bash
   docker exec -it clab-ceos-4s4l-l4h1 ping -c 3 -I bond0.10 192.168.10.1
   ```
   If this fails, the anycast gateway is not configured, or the SVI is down.

2. Is the destination host's MAC learned in EVPN?
   ```bash
   docker exec -it clab-ceos-4s4l-leaf1 Cli -c "show bgp evpn route-type mac-ip"
   # Look for the destination host's MAC and IP
   ```

3. Is the remote VTEP reachable?
   ```bash
   docker exec -it clab-ceos-4s4l-leaf1 Cli -c "show vxlan vtep"
   # The remote leaf's Loopback1 should appear here
   docker exec -it clab-ceos-4s4l-leaf1 Cli -c "ping 10.255.2.3 source Loopback0"
   ```

### `dataplane-vlan10-vlan20-l2-isolation` fails (unexpected ARP entry present)

A VLAN 20 host is resolving a cross-rack ARP entry that should not exist. Most common causes:

1. Incorrect VNI assignment — both racks are using the same VNI for VLAN 20, causing the EVPN route-targets to match and L2 routes to be shared.
2. The test is running immediately after a previous ping test that created ARP entries. The validation script flushes stale ARP entries before checking, but if the test is run manually without the flush, old entries may remain. Run:
   ```bash
   docker exec -it clab-ceos-4s4l-l4h1 ip neigh flush dev bond0.20
   ```
   Then re-run the check.

---

## Nokia Lab Specific

### SR OS nodes take forever to initialize

SR OS simulator nodes regularly take 5–8 minutes to become fully operational. More nodes starting simultaneously means more contention. There is no skip to make them start faster — this is a characteristic of the SR OS simulator. Plan for at least 10 minutes from `clab deploy` to first SSH access on all nodes.

### IS-IS adjacencies are up, but SR labels are not allocated

OSPF-SR or IS-IS SR extensions may not be correctly configured. In SR OS, segment routing must be explicitly enabled:

```
A:admin@PE1# configure router mpls-labels sr-labels start <label-block-start> end <label-block-end>
A:admin@PE1# configure router isis segment-routing sr-ipv4 true
```

Verify SID allocation:
```
A:admin@PE1# show router isis database detail | match "SID\|Prefix"
```

### BGP sessions between core and CsC PEs are not exchanging labels

CsC requires the BGP `label-ipv4` address family (BGP LU) to be negotiated. Verify it is active on both sides:
```
A:admin@CSC1-PE1# show router bgp neighbor <peer-ip> families
```
Look for `Label-IPv4 Unicast` listed as active.

---

## General Networking

### Pings work, but the automation framework reports a failure

The framework makes structured API calls, not raw pings. A manual ping succeeds while the check fails usually means one of:
1. The gNMI session is not reaching the node.
2. The check is looking at the structured state (BGP table, EVPN routes) rather than connectivity.
3. The credentials used by the framework differ from what you are using manually.

Try re-running the validation with verbose output if the framework supports it, or add a print statement to narrow down which check is failing and what response it actually received.

### Two labs deployed simultaneously have IP conflicts

Containerlab uses the management IP addresses specified in the topology file. If two different topologies assign overlapping management IPs (for example, both use 172.20.20.11), Docker bridge routing will be ambiguous. Run only one lab at a time, or separate labs onto different management subnets by modifying the `mgmt.ipv4-subnet` field in the topology YAML.
