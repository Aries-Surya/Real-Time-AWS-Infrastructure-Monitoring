# AWS CloudTrail Configuration and Monitoring - Notes

## Introduction
- Goal: Configure & monitor AWS CloudTrail to track API activity.
- Steps include: enabling CloudTrail, configuring logs, setting S3 permissions, analyzing logs.

---

## 1. Enable CloudTrail
- Go to AWS Management Console
- Open CloudTrail dashboard
- Click **Create Trail**
- Follow wizard, specify S3 bucket for logs

## 2. Configure S3 Bucket Permissions
- Open S3 dashboard
- Select the CloudTrail log bucket
- Set bucket policies to allow CloudTrail write access securely

## 3. Enable Multi-Region Logging
- In CloudTrail settings, turn on **Multi-Region logging**
- Ensures logging across all AWS regions

## 4. Create CloudTrail Insights
- Enable **CloudTrail Insights**
- Monitor for unusual API activity automatically
- Focus on critical API calls indicating security events

## 5. Analyze CloudTrail Logs
- Use AWS Athena or CloudTrail dashboard
- Query logs for specific events or suspicious trends

## 6. Set Up CloudWatch Alarms for CloudTrail Events
- Integrate CloudTrail with CloudWatch
- Create alarms for specific API events
- Configure alarms to send notifications or trigger automated responses

## 7. Incident Response
- On alarm or suspicious activity:
  - Revoke credentials
  - Isolate affected instances
  - Notify security team immediately
