Complimentary

Tryhackme Haker Holiday, day 3

A cloud challenge

“Install the free app and it hands your phone a set of cloud keys, the
same set it hands everyone. They're read-only, but read-only of every
guest's contacts, location, and passwords, not just Lambo's. She gave
consent. Technically.”

<img src="./assets/media/image1.png"
style="width:6.26806in;height:3.25139in" />

<img src="./assets/media/image2.png"
style="width:6.26806in;height:1.49722in" />

<img src="./assets/media/image3.png"
style="width:2.31282in;height:1.64606in" />

<img src="./assets/media/image4.png"
style="width:4.92708in;height:2.60417in" />

In this challenge we were given a website that said that all guests were
given a free account in the wellness centre. At first, I looked around
on the page source and inspected the website.

At fir you can see a few things from the URL alone, it’s a AWS account.
It has Amazon.com at the end and an S3 signature in the middle, which
tell me there is a could account to look for.

http://\[.\]complimentary-wellness-app-332173347248.s3-website-us-east-1.amazonaws.com/

Amazon S3 is a secure, scalable cloud storage service within the AWS
platform that organizations use to store files, back up critical data,
host shared information and manage digital assets. It provides durable,
encrypted storage that can be accessed from anywhere, making it ideal
for both sensitive information and large‑scale collaboration across
teams or entire companies.

But that is what we are trying to test in this CTF, is it secure? In the
java script off this website, I found the entire credentials to use for
the cloud service. Which means, someone was not careful enough while
designing the website or during maintenance.

<img src="./assets/media/image5.png"
style="width:4.09375in;height:1.26042in" />

I needed an identity to act as a “guest” in the wellness app’s cloud
environment. The identity pool was misconfigured, so *anyone* could
request an identity. I received a temporary “user” inside Cognito.

<img src="./assets/media/image6.png"
style="width:5.58411in;height:1.40645in" />

This command takes the Identity ID I got earlier and asks AWS for
**temporary access keys**.

These keys include:

- AccessKeyId

- SecretKey

- SessionToken

I wanted to see whether the identity had permissions to read cloud data.
Because the app was insecure, Cognito gave me **valid AWS credentials**.
I saved these credentials in creds.json.

“aws cognito-identity get-credentials-for-identity \\

--identity-id 'us-east-1:4d571309-b08b-c910-5f3e-840bfee0a451' \\

--region us-east-1 \\

\> creds.json”

I used jq to extract the keys from the JSON file and set them as
environment variables.

“export AWS_ACCESS_KEY_ID=\$(jq -r '.Credentials.AccessKeyId'
creds.json)

export AWS_SECRET_ACCESS_KEY=\$(jq -r '.Credentials.SecretKey'
creds.json)

<img src="./assets/media/image7.png"
style="width:6.26806in;height:3.39375in" />export
AWS_SESSION_TOKEN=\$(jq -r '.Credentials.SessionToken' creds.json) “

Without exporting these values, AWS CLI would have no credentials and
every command would fail.

aws sts get-caller-identity

This command shows **who you are** according to AWS.

**Why you used it**

You wanted to confirm that:

- your credentials were valid

- you were authenticated

- you were using the Cognito unauthenticated role

This proves you successfully assumed the role.

<img src="./assets/media/image8.png"
style="width:6.26129in;height:1.18767in" />

This command reads **every item** in a DynamoDB table.

“aws dynamodb scan --table-name complimentary-GuestWellnessProfiles
--region us-east-1”

I suspected the wellness app stored guest data in DynamoDB. Since the
credentials were overly permissive, you tested whether you could read
the table.

DynamoDB is a **serverless key‑value and document database** provided by
AWS. You don’t manage servers, storage, upgrades, or maintenance — AWS
handles all of that behind the scenes.

<img src="./assets/media/image9.png"
style="width:6.23004in;height:0.31254in" />

By using this this command, after validating that I have my own
credentials, I was able to read **all guest wellness profiles**, proving
the cloud was insecure an find the flag. In contrasts to being able to
see only my own information.

<img src="./assets/media/image10.png"
style="width:6.19878in;height:0.92721in" />

These commands together show:

- The website exposed AWS credentials in JavaScript

- Cognito allowed anyone to request an identity

- The identity had permissions to obtain AWS keys

- Those keys allowed access to DynamoDB guest data

- The cloud configuration was dangerously insecure

This is exactly what the challenge wanted you to discover.

**Scale of Responsibility**

The vulnerabilities uncovered in this challenge highlight failures
across several layers of responsibility within the cloud environment.
Each layer plays a critical role in maintaining security, and a
breakdown at any point can expose sensitive data — as seen in the
Complimentary Wellness App.

**1. Developer Responsibility**

The developers of the wellness app made a critical mistake by embedding
AWS credentials directly inside the website’s JavaScript. This exposed
sensitive access keys to every user who visited the site. Developers are
responsible for:

- keeping secrets out of client‑side code

- following secure coding practices

- validating that cloud resources are accessed safely

In this case, the failure was fundamental: the app shipped with
hard‑coded keys that granted access to real cloud data.

**2. Cloud Architect / DevOps Responsibility**

Even with leaked credentials, proper cloud configuration should have
limited the damage. Instead, the AWS environment was misconfigured:

- Cognito allowed unauthenticated identities to obtain valid AWS
  credentials

- IAM roles were overly permissive

- DynamoDB tables were readable without authentication

Cloud architects and DevOps engineers are responsible for:

- designing secure identity flows

- enforcing least‑privilege permissions

- regularly auditing cloud resources

Here, the cloud environment lacked basic security controls.

**3. Security Team Responsibility**

A security team should detect and prevent these issues long before
deployment. Their responsibilities include:

- reviewing code for exposed secrets

- monitoring for unusual access patterns

- enforcing secure cloud policies

- conducting regular penetration tests

The presence of readable guest wellness profiles suggests no meaningful
security review took place.

**4. Organizational Responsibility**

At the highest level, the organization must enforce policies that
prevent insecure deployments. This includes:

- requiring code reviews

- mandating cloud security standards

- training developers on secure practices

- ensuring compliance with privacy regulations

The organization failed to implement safeguards that would have
prevented the exposure of guest data.

The scale of responsibility shows that this was not a single mistake —
it was a chain of failures across multiple roles. The result was a cloud
environment where:

- anyone could obtain AWS credentials

- anyone could read sensitive guest data

- no monitoring or protection mechanisms were in place

This challenge demonstrates how insecure cloud practices can escalate
into full data compromise, even in a simple “wellness app.”
