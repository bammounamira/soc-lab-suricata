# SOC lab: attack detection with Suricata

Isolated Docker lab: attacker, target, and Suricata watching the target's network card.

## Detection rules (rules/local.rules)
| Attack | Rule | Trigger |
| --- | --- | --- |
| Port scan | LAB many SYNs | 50 SYN packets from one source in 10 s |
| SSH brute force (connection pattern) | LAB repeated SSH connections | 10 SYNs to port 22 in 60 s |
| DNS exfiltration | LAB long DNS query | DNS query name longer than 60 characters |

## Results
Generated with nmap, netcat and dig from the attacker container.
All three rules raised alerts, read from logs/eve.json.

## Limits
- The SSH rule counts connections only; it cannot see failed passwords (SSH is encrypted).
- Thresholds are untuned and not tested against normal traffic yet.
