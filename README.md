# AtlasGuard

AtlasGuard is a planned AIOps platform for network administrators. Its first goal is to answer three questions during an outage. What failed? What evidence explains it? Did the approved repair restore connectivity?

**Status** — Design phase. This repository contains the project plan, monitoring diagram and Python ignore rules. No runnable release is available yet.

## Monitoring architecture (planned)

The lab targets a single PC with 16 GB of RAM. The first test will use two Cisco routers in GNS3 and one lightweight monitoring VM.

- **Prometheus** stores reachability, latency and interface traffic measurements.
- **Grafana** displays those measurements so the operator can compare network conditions before and after a repair.
- **Python** checks thresholds and runs Isolation Forest on the collected metrics. Either can trigger an investigation.

The agent will check live device state over SSH before suggesting a repair. An anomaly score alone cannot authorize a change.

![AtlasGuard workflow in French showing Prometheus and Grafana, anomaly detection, operator approval and recovery checks](AtlasGuard-Supervision.png)

[Download the French architecture diagram (PDF)](AtlasGuard-Supervision.pdf)

## First lab scenario

In an isolated GNS3 lab, two Cisco routers lose their OSPF adjacency. The first end-to-end demonstration will follow these steps.

1. Detect a failed connectivity check and identify the affected routers.
2. Collect interface state and OSPF neighbor information over read-only SSH.
3. Compare the evidence with a known working configuration. If the cause is unclear, report the uncertainty and stop.
4. Show the operator the target, proposed commands, expected impact, rollback plan and verification checks in Telegram.
5. Apply only the exact approved change. A rejected or expired request leaves the lab unchanged.
6. Verify both the OSPF adjacency and client connectivity. Record the outcome in a redacted incident log.

## Lab milestones

- [ ] Demonstrate an OSPF outage, operator-approved repair and independent connectivity check.
- [ ] Confirm that rejected or expired approvals leave the routers unchanged.
- [ ] Measure peak memory use with GNS3, monitoring and local Qwen running together on a 16 GB PC.

## Roadmap

- [ ] Document a reproducible GNS3 topology and collect baseline metrics in Prometheus. Use gNMI where supported and SNMP otherwise.
- [ ] Build a Grafana dashboard for reachability, interface traffic and packet loss.
- [ ] Compare Isolation Forest with fixed thresholds using controlled traffic tests. Report detection time, missed events and false alarms.
- [ ] Use local Qwen to explain diagnostic evidence. Enforce device permissions and command validation independently in Python.
- [ ] Test Telegram approval, Netmiko execution and recovery checks, including rejected changes and failed verification.
- [ ] Add local Asterisk calls through Linphone. Evaluate speech in Moroccan Darija, French and English, starting with one-way alerts.

## Lab safety

Use only authorized lab devices. Keep device images, private configurations, credentials and raw incident logs out of the repository. Use sanitized examples when reporting issues.
