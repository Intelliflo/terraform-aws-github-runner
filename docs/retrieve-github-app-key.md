# Retrieve the GitHub App private key (sbx)

These commands print the private key to the terminal, so don't run them while screen sharing or where output is logged.

## Base64-encoded

```powershell
aws ssm get-parameter --profile sbx-admin --region eu-west-1 --name /github-action-runners/github-app/key_base64 --with-decryption --query Parameter.Value --output text
```

## Decoded PEM

```powershell
$b64 = aws ssm get-parameter --profile sbx-admin --region eu-west-1 --name /github-action-runners/github-app/key_base64 --with-decryption --query Parameter.Value --output text
[Text.Encoding]::ASCII.GetString([Convert]::FromBase64String($b64))
```
