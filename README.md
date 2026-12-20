# AWS EC2 Monitoring with CloudWatch and SNS

## Project Overview
Monitored an Amazon EC2 instance using Amazon CloudWatch and configured an SNS email alert for high CPU utilization.

## Technologies Used
- Amazon EC2
- Amazon CloudWatch
- Amazon SNS
- AWS CloudShell
- AWS CLI

## Implementation
1. Started an existing EC2 instance.
2. Viewed CPUUtilization metrics in CloudWatch.
3. Created a CloudWatch alarm with an 80% CPU threshold, evaluated over 5 minutes.
4. Configured an SNS topic and confirmed an email subscription.
5. Used AWS CloudShell to manually trigger the alarm state.
6. Successfully received an SNS email notification.

## Alarm Configuration
| Setting | Value |
|---|---|
| Metric | CPUUtilization |
| Statistic | Average |
| Period | 5 minutes |
| Threshold | Greater than 80% |
| Evaluation | 1 out of 1 datapoints |
| Notification | Amazon SNS email |

## Verification
```bash
aws cloudwatch set-alarm-state \
  --alarm-name "EC2-High-CPU-Alarm" \
  --state-value ALARM \
  --state-reason "Testing SNS email notification" \
  --region ap-southeast-7
```

**Result:** Successfully received the SNS notification. This validated the notification workflow, not a real high-CPU event.

## Key Lessons
- Monitoring EC2 performance using CloudWatch metrics.
- Creating metric alarms and SNS email notifications.
- Testing alarms using AWS CLI and CloudShell.
- Understanding IAM permission restrictions and least privilege.

## Future Improvements
- Test an alarm using actual CPU load.
- Monitor additional EC2 metrics.
- Automate monitoring infrastructure using Terraform.