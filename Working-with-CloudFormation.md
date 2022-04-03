### Notes on CloudFormation Templates
Understanding CF as presented by Adrian Cantrill's SAA Demos

* For S3 resources in a CF template, the bucket name ***must be unique***
* For EC2 instances, remember that AMI IDs are specific to a region.
* Creating templates with either of the above explicitly hardcoded are considered non-portable. 