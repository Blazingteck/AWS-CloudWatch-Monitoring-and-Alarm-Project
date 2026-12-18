# AWS CloudWatch Monitoring & Alarm Project

Hands-on observability project: monitor an EC2 instance with CloudWatch, trigger a CPU alarm under simulated load, and verify recovery.

**Skills demonstrated:** Amazon CloudWatch (metrics & alarms) · EC2 · Amazon Linux · EC2 Instance Connect · Troubleshooting under load

## Architecture

```
EC2 instance → CloudWatch metrics → CloudWatch alarm (CPU ≥ 70%) → OK / ALARM state changes
```

## What I did

1. Launched a Linux EC2 instance (`cloudwatch-test-server`, t3.micro) and verified health checks.
2. Connected via EC2 Instance Connect.
3. Created a CloudWatch alarm on `CPUUtilization`: threshold ≥ 70%, 1-minute evaluation period.
4. Simulated high CPU load from multiple terminal sessions to push utilization above the threshold.
5. Verified the alarm transitioned **OK → ALARM**.
6. Stopped the load and verified the alarm returned **ALARM → OK** as CPU normalized.

## Why it matters

This is the day-to-day loop of cloud support: detect, alert, verify, and confirm recovery. The same pattern underpins production monitoring for Cloud, DevOps, and SRE teams.

---

*Built by [Michael Onyekachukwu](https://github.com/Blazingteck) — Cloud Engineer (AWS) & Technical Support Specialist.*
