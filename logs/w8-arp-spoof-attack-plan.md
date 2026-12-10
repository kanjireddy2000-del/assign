# Week 8 — ARP Spoofing Attack Plan (Documented, Not Executed)

## Ethical boundary
Running an ARP spoof on enp0s8 (bridged to home LAN) would violate the
brief's isolation rule and the Computer Misuse Act 1990. The lab interface
enp0s9 is attached to an internal network but has no peer host present.
Tools are installed to prove capability; execution is withheld.

## Planned configuration (isolated intnet, two VMs)
Attacker  : ops-01 enp0s9 10.10.10.5/24
Victim    : target-01 10.10.10.10/24 on intnet
Gateway   : gateway-01 10.10.10.1/24 on intnet

## Planned commands (isolated intnet only)
sudo arpspoof -i enp0s9 -t 10.10.10.10 10.10.10.1
sudo arpspoof -i enp0s9 -t 10.10.10.1 10.10.10.10

## Detection controls
- Static ARP entries (CIS Control 12.4)
- arpwatch / Dynamic ARP Inspection
- 802.1X port auth (NIST CSF PR.AC-05)

## Framework mapping
NIST CSF  : PR.AC-05
CIS v8    : Control 12.4
ISO 27001 : A.8.20
