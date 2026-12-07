\# Authentication Investigation



\## Initial authentication activity



After configuring Splunk to collect `/var/log/auth.log`, I started exploring the authentication events being recorded.



I noticed four failed authentication attempts for the `splunk` account. These were from when I'd initially been trying to sign in to Ubuntu and had entered my password incorrectly.



I used SPL to break these down by authentication process:



```spl

index=main sourcetype=linux\_secure "authentication failure"

| rex "pam\_unix\\((?<auth\_process>\[^:]+):auth\\)"

| rex "user=(?<username>\\S+)"

| stats count by username auth\_process

| sort -count

```



The results showed:

\- `gdm-password`: 3 failures

\- `sudo`: 1 failure



The `rhost` field was empty in these events, so no remote host address was recorded. Looking at the processes and timestamps alongside what I was doing at the time, the failures were likely from my own login attempts.



\## Successful session activity



I also searched for session openings to see what successful authentication activity looked like:



```spl

index=main sourcetype=linux\_secure "session opened"

| search "splunk"

| table \_time \_raw

| sort \_time

```



The results included graphical login activity, `sudo` and `pkexec` sessions, as well as recurring `root` sessions associated with CRON.



\## SSH authentication activity



After enabling SSH on Ubuntu, I generated controlled failed login attempts by connecting to `localhost` using the invalid username `wronguser`.



The resulting events included:

\- Invalid user messages

\- PAM authentication failures

\- Failed password events

\- Authentication timeout events



I extracted the username and source IP address using:



```spl

index=main sourcetype=linux\_secure "Failed password"

| rex "Failed password for (invalid user )?(?<username>\\S+) from (?<source\_ip>\\S+)"

| stats count as failed\_attempts by source\_ip username

| sort -failed\_attempts

```



The results showed `wronguser` with six failed attempts from `127.0.0.1`.

