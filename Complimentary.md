# 🌸 Complimentary

### TryHackMe Hacker Holiday — Day 3

> **Challenge type:** Cloud Security  
> **Theme:** Misconfigured AWS identity and permissions

<p align="center">
  <img src="./assets3/image1.png" alt="Complimentary challenge overview" />
</p>

> “The app gave every guest a shared set of cloud keys. They were read-only—but for every guest's contacts, location, and passwords.”

<p align="center">
  <img src="./assets3/image2.png" alt="Complimentary challenge context" />
</p>

<p align="center">
  <img src="./assets3/image3.png" alt="Challenge evidence" width="360" />
</p>

<p align="center">
  <img src="./assets3/image4.png" alt="Challenge evidence" width="700" />
</p>

## 🌷 Starting Point

The wellness centre website appeared to provide every guest with a free account. I began by inspecting the page source and reviewing the website's links and scripts.

The URL immediately revealed that this was an AWS S3-hosted application:

```text
http://complimentary-wellness-app-332173347248.s3-website-us-east-1.amazonaws.com/
```

Amazon S3 is a secure, scalable cloud storage service within AWS. Organizations use it to store files, back up data, host shared information, and manage digital assets. It offers durable storage that can be accessed from anywhere.

The key question was whether this challenge deployment had been configured securely. In the website's JavaScript, I found credentials that should never have been exposed to a public client.

<p align="center">
  <img src="./assets3/image5.png" alt="Exposed credentials in JavaScript" width="650" />
</p>

## 🌸 Requesting a Temporary Identity

The identity pool was misconfigured, allowing **anyone** to request an identity. The application returned a temporary unauthenticated user from AWS Cognito.

<p align="center">
  <img src="./assets3/image6.png" alt="Cognito identity result" width="700" />
</p>

Using the returned Identity ID, I requested temporary AWS credentials:

```bash
aws cognito-identity get-credentials-for-identity \
  --identity-id 'us-east-1:4d571309-b08b-c910-5f3e-840bfee0a451' \
  --region us-east-1 \
  > creds.json
```

The response contains:

- `AccessKeyId`
- `SecretKey`
- `SessionToken`

I extracted the values with `jq` and configured them as environment variables:

```bash
export AWS_ACCESS_KEY_ID="$(jq -r '.Credentials.AccessKeyId' creds.json)"
export AWS_SECRET_ACCESS_KEY="$(jq -r '.Credentials.SecretKey' creds.json)"
export AWS_SESSION_TOKEN="$(jq -r '.Credentials.SessionToken' creds.json)"
```

<p align="center">
  <img src="./assets3/image7.png" alt="AWS credentials configuration" />
</p>

Without these environment variables, the AWS CLI has no credentials and cannot authenticate.

## 💗 Verifying the Identity

I checked the resulting identity with:

```bash
aws sts get-caller-identity
```

This command confirms:

- whether the credentials are valid;
- whether AWS has authenticated the caller; and
- whether the session is using the Cognito unauthenticated role.

<p align="center">
  <img src="./assets3/image8.png" alt="AWS caller identity result" />
</p>

## 🌺 Reading DynamoDB Data

DynamoDB is a serverless key-value and document database from AWS. AWS manages the servers, storage, maintenance, and upgrades.

I scanned the guest wellness profile table:

```bash
aws dynamodb scan \
  --table-name complimentary-GuestWellnessProfiles \
  --region us-east-1
```

<p align="center">
  <img src="./assets3/image9.png" alt="DynamoDB table scan" />
</p>

After confirming that my credentials were valid, I could read the **complete guest wellness profile table**. This provided the flag and demonstrated that guest data was not isolated to the signed-in user.

<p align="center">
  <img src="./assets3/image10.png" alt="Recovered guest data and flag" />
</p>

## 🧁 Findings

The tested configuration exposed multiple weaknesses:

- [x] AWS credentials were embedded in public JavaScript.
- [x] Cognito allowed anyone to obtain an unauthenticated identity.
- [x] The identity received overly permissive AWS permissions.
- [x] Those permissions allowed access to DynamoDB guest data.
- [x] No effective controls prevented unauthorized access or monitoring.

This chain of issues was exactly what the challenge expected us to discover.

## 🌸 Scale of Responsibility

The vulnerability was not caused by a single mistake. It resulted from failures across several layers of responsibility.

### 1. Developer Responsibility

The developers embedded AWS credentials directly in client-side JavaScript and exposed sensitive access keys to every visitor.

Developers should:

- keep secrets out of client-side code;
- follow secure coding practices;
- validate that cloud resources are accessed safely; and
- avoid shipping hard-coded keys.

### 2. Cloud Architect / DevOps Responsibility

Even after credentials are leaked, secure configuration should limit the damage. This environment was misconfigured:

- Cognito allowed unauthenticated identities to obtain valid credentials;
- IAM roles were overly permissive; and
- DynamoDB guest data could be read without proper authorization.

Cloud teams are responsible for:

- designing secure identity flows;
- enforcing least-privilege permissions; and
- regularly auditing cloud resources.

### 3. Security Team Responsibility

A security team should identify and prevent these issues before deployment. That includes:

- reviewing code for exposed secrets;
- monitoring unusual access patterns;
- enforcing secure cloud policies; and
- conducting regular penetration tests.

The readable guest profiles suggested that no meaningful security review had taken place.

### 4. Organizational Responsibility

At the highest level, the organization must establish safeguards that prevent insecure deployments. This includes:

- requiring code reviews;
- mandating cloud-security standards;
- training developers on secure practices; and
- ensuring compliance with privacy regulations.

## 💕 Final Summary

This challenge demonstrated how insecure cloud practices can escalate into full data compromise:

- anyone could obtain AWS credentials;
- anyone could read sensitive guest data; and
- no monitoring or protection mechanisms prevented the exposure.

---

<p align="center"><strong>🌸 Complimentary Wellness App • TryHackMe Cloud Challenge 🌸</strong></p>
