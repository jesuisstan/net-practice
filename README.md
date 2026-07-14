_This project has been created as part of the 42 curriculum by acaren._

# NetPractice

## Description

NetPractice is an introductory networking exercise. The goal is to fix broken
network configurations — invalid IP addresses, missing or wrong subnet masks,
missing default gateways, and incomplete routing tables — so that every host,
router, and switch on a simulated diagram can actually reach its intended
targets.

The project ships a small local web application (`subj/net_practice_starting/`)
that displays a network diagram for each of 10 levels. Each level lists one or more
goals (e.g. "host A needs to communicate with host B") that must turn green
before moving on. The exercises get progressively harder: level 1 is a single
directly-connected pair of hosts, and level 10 is a four-host, two-router,
switch-and-Internet topology requiring careful subnetting (VLSM) and routing
table entries on every device.

This repository contains, for every level: an exported configuration file, a
screenshot of the completed (all-green) level, and a short explanation of the
addressing/routing logic behind the fix, written in both English and Russian.

## Instructions

### Running the training interface

```sh
cd subj/net_practice_starting
./run.sh
```

`run.sh` starts a local Python web server and opens the interface in your
default browser. If it doesn't work automatically, start the server manually
and open the page yourself:

```sh
cd subj/net_practice_starting
python3 -m http.server 49242
# then open http://localhost:49242 in your browser
```

On the welcome page, enter your 42 intranet login (e.g. `acaren`) in the
**Training** tab to get your personal configuration, or use the **Evaluation**
tab to generate a random one for a defense/evaluation session.

### Solving a level

Each level shows a diagram with editable IP address / subnet mask / route
fields (grayed-out fields are fixed and cannot be changed). Edit the
unshaded fields until every goal listed at the top reports **OK**, using the
**Check again** button to validate your changes and the log panel at the
bottom to diagnose failures.

### Subnetting arithmetic (a calculator is enough)

No programming is required to solve any level, but a good chunk of the work is
arithmetic on IP addresses and masks, which is much less error-prone with a
calculator (e.g. `bc`) than by hand:

- **Mask ↔ block size.** A mask octet of `192` means a block size of
  `256 - 192 = 64`; a `/30` (`255.255.255.252`) means block size
  `256 - 252 = 4`. Knowing the block size tells you where one subnet ends and
  the next begins.
- **Network / broadcast address.** For an address `a.b.c.d` with block size
  `n` on the last relevant octet, the network address is `d - (d % n)` and the
  broadcast address is `network + n - 1`; everything strictly between them is
  a usable host address.
- **CIDR ↔ dotted mask.** A `/N` mask's last non-`255` octet equals
  `256 - 2^(8 - N mod 8)` — handy since some levels display the mask as
  `/N` and others as a dotted address.
- **Checking two subnets don't overlap.** Levels from **7** onward require
  **VLSM** (splitting one address block into several smaller, differently
  sized subnets — e.g. one `/24` cut into a `/27`, a `/28`, and a `/30` for
  three different links). A calculator makes it quick to confirm that the
  ranges you pick don't collide, which otherwise shows up as a
  *"Correct IP reached but wrong host"* error in the interface.
- Levels **8** and **10** go a step further: the simulated Internet node only
  has one or a few fixed/route slots, so every "inside" subnet that must be
  reachable from it has to be carved out of (and fit inside) the same
  supernet — again just block-size and range arithmetic.

A worked `bc` session for a concrete case (level 8's Office LAN,
`152.170.73.1/27`):

```sh
$ bc
256 - 224            # mask octet 224 (/27) -> block size
32
1 - (1 % 32)          # network address of host octet .1
0
0 + 32 - 1            # broadcast address of that block
31
256 - 2^(8 - 30 % 8)  # dotted mask for a /30
252
```

Only plain arithmetic is typed in — `bc` never sees an IP address or a mask,
just the numbers this project's formulas above turn them into, which keeps
it well inside "a simple calculator such as `bc`". Anything that accepts an
IP/CIDR directly and returns the subnet for you (an online subnet
calculator, a script, an AI assistant, etc.) is an external tool, not a
calculator, and should not be used during a supervised evaluation — only
`bc` (or an equivalent plain scientific calculator) doing the arithmetic
above.

### Exporting a configuration

Once a level is solved, click **Get my config** to download a small JSON file
describing your changes, then click the button that appears to advance to the
next level.

## Resources

- [RFC 791 – Internet Protocol](https://www.rfc-editor.org/rfc/rfc791) — the
  original IPv4 addressing specification.
- [RFC 1918 – Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918) —
  defines the private address ranges (`10.0.0.0/8`, `172.16.0.0/12`,
  `192.168.0.0/16`) that cannot be routed over the public Internet, a
  constraint directly encountered in levels 9 and 10.
- Networking concepts studied throughout this project: **TCP/IP addressing**,
  **subnet masks** and **CIDR notation**, **VLSM** (variable-length subnet
  masking, used from level 7 onward to carve one address block into several
  non-overlapping subnets), **default gateways** and **routing tables**,
  **routers and switches** (layer 3 vs layer 2 forwarding), and the **OSI
  model** (this project mainly exercises layers 2 and 3 — data link and
  network).
- [Cisco Networking Academy – IP Addressing basics](https://www.netacad.com/) —
  general reference for subnetting and addressing exercises.

### AI usage disclosure

This project was completed with the help of Claude Code (Anthropic), which was
used to:

- Drive the NetPractice web interface end-to-end via a browser-automation
  MCP tool (chrome-devtools): reading each level's diagram and log output,
  filling in IP/mask/route fields, and verifying goals turned green.
- Work out the addressing/routing logic for each level (subnet boundaries,
  VLSM splits, gateway selection, route summarization) based on which fields
  were fixed vs editable and what the in-game log messages reported.
- Write the bilingual (English/Russian) per-level explanations.

All final network configurations were produced by actually solving each level
in the training interface (the "Check again" button reporting all goals as
`OK`) — the AI did not fabricate results.
