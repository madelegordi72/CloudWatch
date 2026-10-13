# Monitoring EC2 CPU Utilization

This project launches an Amazon EC2 instance, creates a CloudWatch alarm on its CPU utilization, sends an email notification through SNS, and configures the alarm to stop the instance when the threshold is breached. A stress test verifies the full alarm workflow.

**Skill:** Leverage CloudWatch Metrics and Alarms
**Course:** IT 442 Cloud Computing, George Mason University (Lab 9: Monitoring Infrastructure)

## Architecture

EC2 instance → CloudWatch metric (`CPUUtilization`) → CloudWatch alarm → SNS topic → email notification and EC2 stop action

## Steps

### 1. Launch the EC2 instance
- Name: `cloudwatch-test-<name>`
- AMI: Amazon Linux 2023 (x86_64)
- Instance type: `t2.micro`
- Key pair: created for SSH access
- Security group: SSH allowed from anywhere (for lab purposes only)
- Advanced details → User data: a bash script that updates packages and installs `stress-ng`

```bash
#!/bin/bash
# Update the installed packages and package cache on your instance.
sudo dnf update -y

# Install the stress-ng tool
sudo dnf install -y stress-ng
```

### 2. Create the CloudWatch alarm
- Metric: `CPUUtilization` for the instance ID above (namespace `AWS/EC2`, statistic `Average`)
- Period: 1 minute
- Condition: Static threshold, `CPUUtilization ≥ 60` for 1 datapoint within 1 minute
- Notification action: "In alarm" state sends to an SNS topic with an email subscription, which must be confirmed
- EC2 action: "In alarm" state → **Stop this instance**
- Alarm name: `<name> High CPU Utilization Alarm`
- Description: "This is an alarm noting your threshold is over or equal to 60"

### 3. Test the alarm
- Ran `stress-ng` on the instance to drive CPU utilization above the threshold.
- The alarm entered the ALARM state, the SNS email notification was received, and the EC2 stop action shut down the instance.
- The instance state changed to **Stopped** in the EC2 console, confirming the action worked.

## Verification

| Item | Result |
|---|---|
| Alarm created | Successfully created with no errors |
| Email notification | Received, confirming ALARM state transition |
| EC2 stop action | Instance stopped automatically |

## Notes

- An earlier test alarm (named "the alarm v2 ec2") triggered the same notification and stop action during setup. The final alarm is the one described above.
- The metric picker briefly showed `MetadataNoToken` while I was browsing metrics. The alarm itself was configured on `CPUUtilization`.
- Instance IDs, account numbers, and email addresses have been redacted.

## Cleanup

Terminate the instance and delete the alarm and SNS topic after grading to avoid charges.
