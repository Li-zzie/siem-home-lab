\# SSH Detection and Monitoring



\## Failed SSH login detection



I created an SPL search to identify repeated failed SSH login attempts. The search extracts the source IP address and counts the failed attempts from each address.



```spl

index=main sourcetype=linux\_secure "Failed password"

| rex "Failed password for (invalid user )?(?<username>\\S+) from (?<source\_ip>\\S+)"

| stats count as failed\_attempts by source\_ip

| where failed\_attempts >= 5

| sort -failed\_attempts

```



The detection uses a threshold of five or more failed password attempts from the same source IP address.



\## Testing the detection



I tested the search by generating multiple failed SSH login attempts against `localhost` using the invalid username `wronguser`.



The search returned six failed attempts from `127.0.0.1`. This included the first test attempt and the five additional attempts generated for testing.



\## SSH monitoring dashboard



I created a Splunk dashboard called \*\*SSH Security Monitoring\*\* to display the authentication activity being collected.



The dashboard contains four panels:



\- \*\*Total failed SSH logins\*\* - displays the total number of failed SSH login events.

\- \*\*Failed SSH logins over time\*\* - shows how failed attempts change over time.

\- \*\*SSH failures by source IP\*\* - displays failed login counts grouped by source IP address.

\- \*\*Failed logins by IP and username\*\* - breaks down failed attempts by both source IP and username.



Screenshot: `../screenshots/dashboard-overview.png`



\## Scheduled alert



I created a scheduled alert called \*\*SSH - Repeated Failed Login Attempts\*\*, using the repeated failed-login detection search.



Alert configuration:



\- \*\*Schedule:\*\* Every 5 minutes

\- \*\*Trigger condition:\*\* Number of results is greater than zero

\- \*\*Threshold:\*\* Five or more failed SSH attempts from the same source IP



The alert was enabled and appeared in Splunk's Triggered Alerts after the test activity was generated.



Screenshot: `../screenshots/triggered-alert.png`



The alert currently records triggered events in Splunk. Email notifications have not been configured.



Screenshot: `../screenshots/ssh-detection.png`

