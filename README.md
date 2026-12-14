# AWS CloudWatch CPU Monitoring with SNS Alerting

## 📌 Project Overview

This project demonstrates how to monitor the CPU utilization of an Amazon EC2 instance using **Amazon CloudWatch** and receive automated email notifications through **Amazon SNS (Simple Notification Service)** whenever CPU utilization exceeds a predefined threshold.

The main objective is to implement basic AWS monitoring and alerting to help identify high CPU usage and improve infrastructure monitoring.

## 🎯 Objectives

- Launch and configure an Amazon EC2 instance.
- Monitor CPU utilization using Amazon CloudWatch.
- Create a CloudWatch alarm based on CPU usage.
- Configure an Amazon SNS topic for notifications.
- Subscribe an email address to the SNS topic.
- Receive email alerts when the CPU threshold is breached.

## 🛠️ Technologies Used

| Service | Purpose |
|---|---|
| Amazon EC2 | Virtual server |
| Amazon CloudWatch | CPU monitoring |
| Amazon SNS | Email notifications |
| AWS Management Console | Resource configuration |

## 🏗️ Architecture

The project follows this monitoring workflow:

1. An EC2 instance runs in AWS.
2. CloudWatch collects CPU utilization metrics.
3. A CloudWatch alarm monitors CPU usage against the configured threshold.
4. When the threshold is breached, the alarm triggers an SNS notification.
5. SNS sends an email notification to the subscribed email address.

## ⚙️ Implementation Steps

### Step 1: Launch EC2 Instance
- Open the AWS Management Console.
- Navigate to Amazon EC2.
- Launch an EC2 instance.
- Configure the instance and launch it.

### Step 2: Configure CloudWatch
- Open Amazon CloudWatch.
- Navigate to Metrics.
- Select EC2 metrics.
- Choose the CPUUtilization metric for the instance.

### Step 3: Create CloudWatch Alarm
- Navigate to CloudWatch Alarms.
- Create a new alarm.
- Select the EC2 CPUUtilization metric.
- Configure the desired CPU threshold.
- Set the alarm condition.

### Step 4: Configure SNS Notifications
- Open Amazon SNS.
- Create an SNS topic.
- Create an email subscription.
- Confirm the subscription through the email received.

### Step 5: Connect SNS with CloudWatch
- Select the SNS topic as the alarm notification action.
- Save the CloudWatch alarm configuration.
- Verify the notification setup.

### Step 6: Verify Monitoring and Alerts
- Check the CloudWatch alarm status.
- Verify that notifications are delivered when the configured alarm condition is met.

## 📸 Project Screenshots

Screenshots of the AWS implementation are available below.

<!-- Add your screenshots to the screenshots folder and replace these placeholders -->

### 1. EC2 Instance
![EC2 Instance](screenshots/ec2-instance.png)

### 2. CloudWatch CPU Metrics
![CloudWatch Metrics](screenshots/cloudwatch-metrics.png)

### 3. CloudWatch Alarm
![CloudWatch Alarm](screenshots/cloudwatch-alarm.png)

### 4. SNS Topic and Subscription
![SNS Configuration](screenshots/sns-topic.png)

### 5. Email Notification
![SNS Email Notification](screenshots/sns-notification.png)

## ✅ Expected Outcome

- Successful monitoring of EC2 CPU utilization.
- CloudWatch alarm configured with a CPU threshold.
- SNS email notification integration.
- Automated alerting when the configured alarm condition is reached.

## 📚 Key Learnings

- Understanding Amazon EC2.
- Monitoring AWS resources using CloudWatch.
- Creating and configuring CloudWatch alarms.
- Working with Amazon SNS.
- Integrating AWS monitoring services with notification systems.

## 🚀 Conclusion

This project demonstrates how Amazon CloudWatch and Amazon SNS can work together to monitor EC2 CPU utilization and provide automated email alerts.

It provides practical exposure to AWS monitoring, cloud infrastructure management, and notification services.

## 👩‍💻 Author

**Bhavitha Atla**

GitHub: [BHAVITHAATLA09](https://github.com/BHAVITHAATLA09)