Network-connected devices record activity in logs. Here’s an example of how to view logs on a Windows machine:

1. Windows machine

  Open the Run dialog, type eventvwr.msc, and press Enter to launch Event Viewer. In the left pane, review the Application and System logs, where application and system errors are recorded.

Event Viewer can help identify errors and investigate issues. Once the cause is understood, the relevant service or application may be restarted if appropriate.

Windows endpoint logs can be forwarded to a SIEM when log collection is configured.

![Event_Viewer](image-2.png)

(When a Windows system experienced a disk-space issue, I followed the administrator’s instructions during night shifts to access the affected drive and delete the largest log files.)




2. Linux Machine

  Linux Log Monitoring and Disk-Space Response
Linux systems store event, error, and warning logs, which can be forwarded to a SIEM for continuous monitoring. Common log locations include:

/var/log/httpd: HTTP request, response, and error logs

/var/log/cron: Events related to scheduled cron jobs

→In my previous role, when the server-monitoring solution generated a filesystem alert, I checked the relevant log filesystem (such as /var/logs). If disk usage exceeded the 90% threshold, I notified the administrator by phone. During night shifts, I followed prior instructions to log in with an authorized administrator account, investigate the issue using Linux commands, and free up disk space under the administrator’s direction.

Typical checks included reviewing filesystem usage and identifying which files or directories were consuming the most space. I would not describe deleting all files in a log directory as a general procedure; log cleanup should be limited to approved files and follow the organization’s retention and recovery procedures.

These actions helped reduce the risk of log loss or service impact caused by a full log filesystem. The servers I supported mainly ran Red Hat Enterprise Linux 7 or 8.4, so these Linux commands were commonly used in my work.

---------------------------------------------------------------------------------------------------------------------

Each SIEM or logging setup has its own methods for collecting logs. Common examples include:

Splunk and ELK: An administrator configures the data sources and collection method. Forwarders or agents then continuously send logs to the platform.

Syslog: Configure the destination and transport method, then verify that logs are being received correctly.

![Splunk_logs](image-3.png)

(Splunk supports several methods for collecting logs.)

SIEM Detection Rules and Alert Triage

SIEM solutions use detection rules to evaluate log events and generate alerts when specified conditions are met. For example:

►If a user has five failed login attempts within 10 seconds, generate an alert for Multiple Failed Login Attempts.

►Generate an alert when Windows event logs show a specified Event ID and the execution of the whoami process.

-When monitoring a SIEM, analysts often spend much of their time reviewing dashboards. When an alert is triggered, they examine the related events and determine whether the activity meets the alert conditions. This requires the ability to identify and filter out false positives.

False positive: Tune the detection rule, if appropriate, to reduce similar false positives.

True positive: Investigate further.
Confirmed suspicious activity: Follow the incident response process, which may include isolating the affected host.

---------------------------------------------------------------------------------------------------------------------

→In my previous role, host isolation was handled by the Information Security team. Our process involved monitoring alerts through the WAF platform, notifying the team, and having them block the relevant IP address.

(Event ID 104 is generated when an event log is cleared.)

Based on my monitoring experience, when a CPU or memory usage alert occurred, I observed the system for one hour and notified the manager if the alert remained active. Some server, batch-job, and security alerts were designated in advance as not requiring notification. It was important to keep those exception lists up to date and communicate with the relevant teams in advance.

