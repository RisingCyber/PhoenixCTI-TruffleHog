What it detects
This rule monitors AWS CloudTrail for GetCallerIdentity API calls bearing a TruffleHog or Kali Linux user agent string. When threat actors steal cloud credentials as observed in the TeamPCP campaign targeting Trivy, KICS, LiteLLM, and Telnyx. TruffleHog is typically the first tool used to confirm whether those credentials are still active. That verification step leaves a reliable fingerprint in CloudTrail logs.

##How to use it

Requires AWS CloudTrail to be enabled and ingested into your SIEM
Convert to your backend using the Sigma CLI: sigma convert -t splunk PhoenixCTI.yml
Supports Splunk, Elastic, Microsoft Sentinel, and Chronicle out of the box
Filter out known-good scanner identities by suppressing your internal IAM roles or by enforcing the --user-agent-suffix flag on authorised TruffleHog scans (e.g. TruffleHog InternalScan)

##When it fires, investigate

Is the IAM identity recognised and does it have a legitimate reason to run TruffleHog?
What API calls follow GetCallerIdentity from the same identity? Look for ListRoles, ListBuckets, DescribeInstances — rapid enumeration is the red flag
Check for tpcp.tar.gz in process or network logs and outbound connections to checkmarx[.]zone or models.litellm[.]cloud