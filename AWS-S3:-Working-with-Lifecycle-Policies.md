# Create a Lifecycle Policy to permanently delete objects after X days for non-versioned buckets
I've been working to configure syslogging in my environment for the past few months and one config that changed on me recently are syslog events from CarbonBlack Cloud. Even for a small to medium sized business, the amount of syslog events can add up quickly and you can really start to see your S3 bucket(s) start to grow.

In matter of about a week I watched my bucket go from 20GB to 129GB so I knew I had to apply a lifecycle policy to objects stored in this bucket. Sumo Logic would take care of my long term retention and I no longer needed objects in the bucket once they were ingested by Sumo.

1. Navigate to the bucket you want to create a Lifecycle Policy for. Select the **Management** tab

![image](https://user-images.githubusercontent.com/97760603/157334174-480a9b71-f674-40cb-b124-be3adeafcfb6.png)

2. Click **Create lifecycle rule** to start defining your policy

3. Name your Lifecycle policy so its easy to identify. In this first section, you can also define whether or not the policy applies to everything or if you want to filter anything out. In my case, I need everything deleted. You'll need to confirm that you want it applied to all objects in the bucket when selecting this option.

![image](https://user-images.githubusercontent.com/97760603/157334456-4c642031-4044-4b17-98b3-8ccea8f9a22c.png)

4. Select the Lifecycle rule action: **Expire current versions of objects**. As this bucket does **not** have versioning enabled, the objects inside will be deleted permanently (we'll see this described in the following step).

![image](https://user-images.githubusercontent.com/97760603/157334658-688f39eb-6e38-4ce5-8cea-dd904ffee4d9.png)

5. Define the **number of days after object creation** to expire current version of objects. See the description underlined below. **For non-versioned buckets, Amazon S3 permanently removes the object.**

![image](https://user-images.githubusercontent.com/97760603/157334834-5b51dc3b-8281-4865-8192-476ac4bd9d09.png)

6. Click **Create Rule** to complete the process and you're done.

You'll be returned to the main Lifecycle policy screen showing you that the policy was created successfully. 
![image](https://user-images.githubusercontent.com/97760603/157334890-34bdfd5a-dc1d-4d1d-af67-413e0006ae3d.png)

I have not found direct documentation correlating this but apparently it can take up to **48 hours** for the Lifecycle policy to be applied.

As of 03/11 (a few days after initially posting this article) I can confirm that the lifecycle policy is in effect. See the storage metrics below.

![image](https://user-images.githubusercontent.com/97760603/157934089-ff3ee7a1-4771-4570-af2f-39ede5eb9b07.png)


