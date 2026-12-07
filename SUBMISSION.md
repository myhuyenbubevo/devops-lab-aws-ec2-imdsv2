# Submission

Fork URL: https://github.com/myhuyenbubevo/devops-lab-aws-ec2-imdsv2

## Files to commit

- [x] `notes.md` with your commands and what you saw (optional)

## Questions

Answer in your own words. Where a question asks for output, paste it in a code block.

### Q1. Paste the command and the (redacted) output that fetched the role credentials from `169.254.169.254` with IMDSv1. Which three values did you get and what could you do with them from your laptop?

**Your answer:**

1. Command: ubuntu@ip-172-31-0-116:~$ curl -s http://169.254.169.254/latest/meta-data/iam/security-credentials/clippy-imds-role-my
2. Output: {
  "Code" : "Success",
  "LastUpdated" : "2026-12-07T13:21:46Z",
  "Type" : "AWS-XXX",
  "AccessKeyId" : "XXX",
  "SecretAccessKey" : "XXX",
  "Token" : "XXXX=",
  "Expiration" : "2026-12-07T19:57:31Z"
3. I got the Access Key ID, SecretAccessKey and Token from the metadata service. The credentials can be exported on my laptop. Now its possible to hack inside the account with my laptop using these credentials 

### Q2. Paste the `aws ec2 modify-instance-metadata-options` you used and the failed request afterwards. What is different about an IMDSv2 request, and why does a simple SSRF bug usually fail against it?

**Your answer:**

1. Command: buvo@LAPTOP-HJM98DG3:~$ aws ec2 modify-instance-metadata-options --instance-id i-09b279822450f1b27   --http-tokens required --http-put-response-hop-limit 1 --http-endpoint enabled 
2. Output: ubuntu@ip-172-31-0-116:~$ curl -s -o /dev/null -w '%{http_code}\n' http://169.254.169.254/latest/meta-data/iam/security-credentials/     # 401
401 -> it shows 401 Error Unauthorized
3. 
IMDSv2 requires two steps instead of one: first a PUT request to get a temporary session token, and then a GET request that includes that toker. A simple SSRF bug usually only triggers basic GET requests without Token  PUT so it gets blocked with 401 Unauthorized.

### Q3. Paste the output of `./verify.sh`. It must end with **ALL CHECKS PASSED**.

**Your answer:**

buvo@LAPTOP-HJM98DG3:~/devops-lab-aws-ec2-imdsv2$ ./verify.sh
Your handle (from your IAM user name): my
== The server ==
PASS  one running server tagged lab=aws-ec2-imdsv2 and student=my
PASS  IMDSv2 is REQUIRED (HttpTokens = required)
PASS  the hop limit is 1 (a container or a proxy one hop away cannot reach the metadata service)
PASS  the metadata service is still enabled (the role must keep working)
PASS  a role is attached through an instance profile
PASS  the role has no AWS managed policy (the broad AmazonS3ReadOnlyAccess is gone)
PASS  any permission it still has is narrow: no '*' in actions or resources (an empty policy is fine)
PASS  SSH (22) is allowed from one /32 address only
PASS  only ports 22 and 80 are open
== The attack, from inside the server ==
PASS  IMDSv1 (a plain GET, the way an SSRF bug makes it) is refused with 401
PASS  IMDSv2 (PUT for a token, then GET with the token) still works: 200
PASS  Clippy still answers on port 80

ALL CHECKS PASSED (12/12)

### Q4. **Tear down.** Paste the output of `./verify-teardown.sh`. It must end with **TEARDOWN VERIFIED**.

**Your answer:**
buvo@LAPTOP-HJM98DG3:~/devops-lab-aws-ec2-imdsv2$ ./verify-teardown.sh
Checking account 686699774218, region us-east-1, handle my
PASS  no running or stopped server tagged lab=aws-ec2-imdsv2 and student=my
PASS  no security group clippy-imds-my
PASS  no key pair clippy-imds-my
PASS  no role or instance profile clippy-imds-role-my
PASS  no clippy-imds.pem file left

TEARDOWN VERIFIED (5/5) in account 686699774218

