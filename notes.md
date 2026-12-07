## Act 1 – Be the attacker (IMDSv1)
- Connected to EC2 instance via SSH.
- check metadata service (`169.254.169.254`) without a token (IMDSv1) and retrieved temporary IAM credentials for `clippy-imds-role-my`.
- Exported credentials locally (`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN`).
- Verified identity via `aws sts get-caller-identity` (showed `assumed-role/clippy-imds-role-my`) and listed buckets with `aws s3 ls`.
- Cleared credentials with `unset`.

## Act 2 – Close the hole
- Enforced IMDSv2 and set hop limit to 1:
  `aws ec2 modify-instance-metadata-options --instance-id --http-tokens required --http-put-response-hop-limit 1 --http-endpoint enabled`
- Detached unnecessary `AmazonS3ReadOnlyAccess` policy from `clippy-imds-role-my` (Principle of Least Privilege).
- Tested on the server:
  - IMDSv1 `GET` request returned `401` (Unauthorized).
  - IMDSv2 `PUT` token + `GET` request succeeded and returned the role name.

## Part 3 – Verification
- Ran `./verify.sh` -> `ALL CHECKS PASSED`.
