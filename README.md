# Packet Tracer Lab: Use the ping Command

Use `ping` to isolate why some PCs cannot reach a website, even though every PC has static IP addressing. Comparing a ping by **name** with a ping by **IP address** shows whether the fault lies in basic connectivity or in name resolution (DNS).

**Tools:** Cisco Packet Tracer · **Topics:** `ping`, DNS name resolution, `ipconfig /all`, IP configuration, troubleshooting methodology

---

## Scenario

A small business owner learns that some users cannot access a website. All PCs are configured with static IP addressing. The web server is `www.cisco.pka`.

![Topology](screenshots/01-topology.png)

---

## Troubleshooting method

The lab follows a simple, repeatable approach:

1. **Test** each PC by opening `www.cisco.pka` in its web browser to find the PCs that fail.
2. **Ping the name** from a failing PC, then from a working PC, and compare.
3. **Ping the IP address** of the server from the failing PC.
4. **Compare `ipconfig /all`** output, especially the DNS server entry, between working and failing PCs.
5. **Fix** the difference in IP Configuration and **verify** in the browser.

---

## Step-by-step guide

### Part 1: Verify connectivity
On every PC: **Desktop → Web Browser**, enter `www.cisco.pka`. Allow up to a minute after opening the file, because devices need time to boot. Note which PCs fail to load the page.

![Web browser tests](screenshots/02-browser-tests.png)

### Part 2: Ping the web server by name from a failing PC
```
C:\> ping www.cisco.pka
```
The name cannot be resolved, so there is no reply from the server.

### Part 3: Ping the web server by name from a working PC
```
C:\> ping www.cisco.pka
```
The name resolves, and the reply shows the **IP address of the web server**. Record this address.

### Part 4: Ping the server's IP address from a failing PC
```
C:\> ping <web server IP address>
```
A reply means the PC can reach the server by IP address but not by name. This points to a **DNS configuration problem on the PC**, not a connectivity problem.

![Ping by name versus by IP](screenshots/03-ping-comparison.png)

### Part 5: Compare the DNS server information
```
C:\> ipconfig /all
```
Run it on a working PC and on a failing PC, and compare the **DNS Servers** entries. On the failing PC they do not match.

### Part 6: Correct the configuration
1. Failing PC → **Desktop → IP Configuration**.
2. Set the **DNS Server** to the same address the working PCs use.
3. Open `www.cisco.pka` in the browser to confirm the page loads.

![Page loads after the fix](screenshots/04-fixed.png)

---

## Interpreting the results

| Test result | What it means |
|---|---|
| Ping by IP works, ping by name fails | Basic connectivity is fine. Name resolution (DNS) is failing |
| Ping by IP also fails | Check the IP address, subnet mask, default gateway, and cabling |
| Ping by name works from other PCs | The DNS server and web server are healthy. The fault is local to the failing PC |
| DNS Servers entry differs from working PCs | The PC points to a wrong or missing DNS server |

## Troubleshooting

| Problem | Fix |
|---|---|
| All PCs seem to fail right after opening the file | Devices are still booting. Wait a minute or use *Fast Forward Time* |
| `Ping request could not find host` | The name was not resolved. Check the DNS Server setting |
| Name still not resolved after editing | Confirm the DNS address was saved in IP Configuration, then retest in the browser |
| Changed other fields by mistake | Only the field that differs from the working PCs should be changed |

## What I learned

- Pinging by name and by IP address separates a DNS problem from a connectivity problem
- A PC needs a correct DNS server address to translate domain names, even when everything else is configured properly
- `ipconfig /all` allows a quick comparison between a failing and a working host
- A structured method (test, compare, isolate, fix, verify) saves time when troubleshooting

## Files

```
.
├── README.md
├── use-ping-command.pka    # Packet Tracer activity file
└── screenshots/
    ├── 01-topology.png
    ├── 02-browser-tests.png
    ├── 03-ping-comparison.png
    └── 04-fixed.png
```

## Source

Based on the Cisco Networking Academy Packet Tracer activity *Use the ping Command*.
