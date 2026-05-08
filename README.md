# EC2 Monitoring & Incident Alerting

CloudWatch alarms with SNS-based email notifications for a Linux web server running on EC2. Built to mirror the SLA-driven, incident-management patterns I worked with daily in regulated banking IT environments — translated to AWS-native services.

This is the third of three AWS portfolio projects, completing the set with a focus on **operations** to complement the [static site](https://github.com/walczakwiktor/portfolio-site) (delivery) and [serverless counter](https://github.com/walczakwiktor/visitor-counter) (compute).

---

## Architecture

![Architecture diagram](./architecture.png)

The flow:

1. An EC2 instance runs a small nginx web server in `eu-central-1`.
2. The instance reports CPU and status-check metrics to **CloudWatch** every minute (no agent needed — these are basic-tier metrics provided by the EC2 hypervisor).
3. Two **CloudWatch alarms** evaluate the metrics on a 1-minute period:
   - `web-monitor-high-cpu` — fires if `CPUUtilization > 70%` (overload condition).
   - `web-monitor-status-fail` — fires if `StatusCheckFailed_Instance ≥ 1` (instance frozen / unreachable).
4. When an alarm transitions to `In alarm`, CloudWatch publishes a message to an **SNS topic** (`ec2-alerts`).
5. The SNS topic has an email subscription, so the alert lands in my inbox within seconds.
6. When the metric recovers, the alarm transitions back to `OK` and a recovery notification is published.

End-to-end latency from threshold breach to email: typically **under 90 seconds**.

---

## Why these two alarms

The two alarms cover the two distinct failure modes operations engineers actually care about:

| Alarm | Failure mode | SLA dimension |
|---|---|---|
| `web-monitor-high-cpu` | Overload — instance is up but slow | Response time / latency |
| `web-monitor-status-fail` | Total outage — instance frozen, hardware failure, network unreachable | Availability / uptime |

A monitoring setup with only one of these would miss half the incidents. A real production system would add more (memory, disk, application-layer health checks, log-pattern alerts), but these two are the foundational pair every operations engineer should have for any compute resource.

---

## Validating the pipeline end-to-end

Setting up alarms is easy. Proving they actually fire when something breaks is the part that matters. I deliberately drove the CPU to 100% using the Linux `stress` utility:

```bash
stress --cpu 2 --timeout 300
```

This spawns two CPU-burning processes for 5 minutes — the t3.micro has 2 vCPUs, so they're fully saturated.

### Evidence — alarm fires

Within 2 minutes of starting `stress`, the CPU alarm transitioned from `OK` → `In alarm`:

![CloudWatch alarm in red In alarm state](./alarm.png)

### Evidence — email delivered

About 60 seconds after the state change, the SNS notification arrived in my inbox with the full alarm context — name, threshold, actual value, datapoints, ARN:

![SNS email notification](./alarm1.png)

### Evidence — alarm history (full lifecycle)

The History tab on the alarm shows the entire detection-and-recovery cycle in one view: alarm created → entered OK after first datapoints → state transition to `In alarm` when CPU exceeded 70% → SNS action successfully executed → state transition back to `OK` once CPU returned below threshold:

![Alarm history showing full lifecycle](./alarm2.png)

This is the screenshot I'd send to a manager during a postmortem to prove the monitoring did its job.

---

## Services used

- **Amazon EC2** — t3.micro running Amazon Linux 2023 with nginx. Free Tier eligible. Terminated after the project to avoid running costs (this matters — see "Cost & cleanup" below).
- **Amazon CloudWatch** — basic monitoring (built-in, free, 1-minute granularity for status checks, 5-minute default for CPU which I tightened to 1 minute).
- **Amazon SNS** — Standard topic. One email subscription, confirmed via the AWS verification flow.
- **IAM** — used implicitly: CloudWatch needs no extra IAM to read EC2 metrics; SNS topic policy authorises CloudWatch to publish.

---

## Key design decisions

- **Alarm period: 1 minute, threshold: 1 datapoint.** A noisier setup (3-of-5 datapoints) reduces false positives but delays detection. For a portfolio demo, faster detection makes the validation workflow cleaner. In production I'd tune this based on real noise patterns and SLO targets.
- **CPU threshold: 70%, not 90%.** 70% gives operators headroom to investigate before the instance is fully saturated. By the time CPU is 90%+, response times are already degraded for end users.
- **SSH inbound restricted to my IP, HTTP open to all.** SSH from `0.0.0.0/0` is one of the most common AWS misconfigurations and a frequent breach vector. HTTP being open is fine because nginx is serving public content.
- **Used Amazon Linux 2023 + `dnf`, not Amazon Linux 2 + `yum`.** AL2023 is the supported standard going forward; building muscle memory on the current toolchain rather than the deprecated one.
- **Email subscription, not SMS or webhook.** Email is the lowest-friction option for a single-engineer demo. In a real environment this would feed into PagerDuty / Opsgenie / a Slack channel via the chatbot integration.

---

## What I learned

- **Validation is the project.** Creating alarms is the easy part — actually triggering them on purpose, watching the email arrive, and correlating the CloudWatch history with the timestamps in the email is what teaches you the system. Anyone can click through the AWS console; the proof is in the controlled failure test.
- **`StatusCheckFailed_Instance` is reported as 0 or 1, not a percentage.** This caught me out at first — I was setting the threshold to `> 70` until I read the metric description. Threshold should be `≥ 1`.
- **Recovery emails are easily caught by spam filters.** My alarm email landed in my inbox; the recovery email got filtered. The alarm history view in CloudWatch is more reliable than email for confirming the full incident lifecycle, which is itself a useful production lesson.
- **Free Tier discipline is a real skill.** EC2 is the only service in this set of three projects that costs money if forgotten. Building the habit of "every session ends with `terminate instance`" is the actual transferable lesson, not the AWS service knowledge.
- **The mental model from regulated banking IT applies directly.** The thinking is the same: define the failure modes that matter for the SLA, set thresholds with appropriate sensitivity, route alerts to people who can act on them, document the response. The AWS-specific syntax is the easy part.

---

## What I would do differently

- **CloudWatch agent for memory and disk metrics.** EC2 hypervisor metrics don't include memory utilisation or disk usage — for those you have to install the CloudWatch agent on the instance. A real production monitoring setup would include both, with separate alarms.
- **Composite alarm for "the website is down".** A composite alarm combining `StatusCheckFailed_Instance` with an HTTP synthetic check (CloudWatch Synthetics or a third-party tool) would catch user-visible outages even when the instance itself reports healthy.
- **Auto-recovery actions.** CloudWatch alarms can trigger EC2 actions directly (reboot, recover, terminate). For the status-check alarm, an automatic recovery action would resolve transient hardware-host issues without needing human intervention.
- **Dashboard, not just alarms.** A CloudWatch dashboard combining CPU, network, status checks, and HTTP response times would give a single-pane-of-glass view — the kind of thing you'd put on a TV in a NOC.
- **Infrastructure-as-code.** Like the other two projects, this was built click-ops. Real infrastructure should be expressed in Terraform or CloudFormation so it's reproducible, version-controlled, and reviewable.
- **Tighten alarm tuning to reduce false positives.** A single 1-minute datapoint above 70% can be a transient blip, not a real problem. Production alarms typically use `M out of N datapoints` thresholds (e.g. 3 out of 5 minutes above 70%) to balance sensitivity with noise.

---

## Cost & cleanup

Everything in this project stays within AWS Free Tier for low usage:

- EC2 t3.micro: 750 hours/month free (one instance running 24/7 just barely fits)
- CloudWatch alarms: 10 free metric alarms
- SNS: 1,000 free email notifications per month
- Data transfer: minimal at this scale

**Critical cleanup:** EC2 is the only service here that incurs real charges if forgotten. After collecting the validation evidence, I terminated the instance. In a real-world setting I'd also delete the security group and key pair as part of full teardown. The `.pem` key file becomes useless once the key pair is deleted from AWS — it can't be regenerated, but it also can't be used.

---

## Deploying this yourself

1. **SNS:** Create a Standard topic `ec2-alerts`. Add an email subscription and confirm it via the verification email.
2. **EC2:** Launch a t3.micro with Amazon Linux 2023. Open inbound SSH (your IP) and HTTP (0.0.0.0/0). Save the .pem key somewhere safe.
3. **Install nginx:** SSH in. `sudo dnf install -y nginx stress`, `sudo systemctl enable --now nginx`, optionally drop a custom `index.html` into `/usr/share/nginx/html/`.
4. **CloudWatch:** Create two alarms targeting the SNS topic — `CPUUtilization > 70%` and `StatusCheckFailed_Instance ≥ 1`, both 1-minute periods.
5. **Validate:** SSH in and run `stress --cpu 2 --timeout 300`. Watch the alarm flip and the email arrive.
6. **Tear down:** Terminate the EC2 instance when done.

---

## About me

IT Support and Operations professional with 8+ years of international experience across IT service desk, technical client support, and SLA-driven enterprise environments. AWS Certified Cloud Practitioner.

This project explicitly bridges my prior incident-management background with cloud-native operational tooling.

- [Project 1 — Portfolio site](https://github.com/walczakwiktor/portfolio-site) (S3 + CloudFront)
- [Project 2 — Visitor counter](https://github.com/walczakwiktor/visitor-counter) (Lambda + API Gateway + DynamoDB)
- **Project 3 — EC2 monitoring & alerting** (this repo)
