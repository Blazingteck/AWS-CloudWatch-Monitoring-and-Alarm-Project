AWS CloudWatch Monitoring and Alarm Project

Project Overview

In this project, I deployed an Amazon EC2 instance and used AWS CloudWatch to monitor system performance. I created a CloudWatch Alarm that automatically triggered when CPU utilization exceeded a specified threshold and returned to an OK state once resource usage normalized.

This project demonstrates practical cloud monitoring, observability, and troubleshooting skills commonly used by Cloud Engineers, DevOps Engineers, and Site Reliability Engineers (SREs).

---

 Technologies Used

* Amazon EC2
* Amazon CloudWatch
* Linux (Amazon Linux)
* EC2 Instance Connect

---

Project Objectives

* Launch an EC2 instance
* Monitor CPU utilization using CloudWatch
* Create a CloudWatch Alarm
* Simulate high CPU usage
* Trigger the alarm automatically
* Restore the alarm to OK status

---

Architecture

EC2 Instance → CloudWatch Metrics → CloudWatch Alarm → Alarm State Change

---

Step 1: Launch EC2 Instance

Created a Linux EC2 instance named:

**cloudwatch-test-server**

Instance Type:

**t3.micro**

The instance successfully passed all health checks and became available for monitoring.

Screenshot

(Add EC2 Instance screenshot here)

---

Step 2: Connect to EC2

Connected to the EC2 instance using EC2 Instance Connect and verified server accessibility.

Screenshot

(Add terminal connection screenshot here)

---

Step 3: Create CloudWatch Alarm

Created a CloudWatch Alarm using the following settings:

* Metric: CPUUtilization
* Threshold: 70%
* Condition: Greater than or Equal To
* Evaluation Period: 1 Minute

Screenshot

(Add CloudWatch Alarm configuration screenshot here)

---

Step 4: Simulate High CPU Utilization

Generated artificial CPU load on the Linux server using the command:

```bash
yes > /dev/null
```

Opened multiple terminal sessions and ran the command simultaneously to push CPU utilization above the configured threshold.

Screenshot

(Add terminal screenshot showing high CPU usage here)

---

Step 5: Alarm Triggered

CloudWatch detected CPU utilization above 70%.

The alarm automatically changed from:

**OK → ALARM**

This demonstrates proactive monitoring and alerting capabilities within AWS.

Screenshot

(Add CloudWatch alarm showing ALARM state here)

---

Step 6: Stop CPU Load

Stopped the running processes and allowed CPU utilization to return to normal.

CPU metrics gradually decreased.

Screenshot

(Add CPU graph screenshot here)

---

Step 7: Alarm Returned to OK

After CPU utilization dropped below the threshold, CloudWatch automatically changed the alarm state from:

**ALARM → OK**

This verified successful alarm recovery behavior.

Screenshot

(Add CloudWatch alarm showing OK state here)

---

 Results

Successfully monitored an EC2 instance using AWS CloudWatch.

Successfully created and tested a CPU Utilization Alarm.

Successfully triggered and recovered the alarm using simulated workloads.

Successfully gained hands-on experience with AWS monitoring and observability tools.

---

Skills Demonstrated

* AWS CloudWatch
* Amazon EC2
* Linux Administration
* Monitoring and Observability
* Cloud Operations
* Cloud Troubleshooting
* Performance Monitoring

---

Key Takeaways

CloudWatch enables organizations to proactively monitor infrastructure, identify performance bottlenecks, and respond to operational issues before they affect end users.

This project provided practical experience in creating alerts, interpreting metrics, and understanding how monitoring supports reliability in cloud environments.

---

Author

**Michael Onyekachukwu**

Cloud Engineer | AWS Practitioner | Linux Enthusiast | Cloud Security Learner
