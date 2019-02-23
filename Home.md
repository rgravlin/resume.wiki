Welcome to the resume wiki!

Plans to implement:

# Support
* Concurrency
* Multi-Region setup
* Route53 HA failover
* Leverage AWS Code* Terraform to create artifact pipeline for delivery

# UI
* Stream Terraform log output
* Kill switch for region/vpc/ec2/etc to force failover

# Add AWS Resources
* Lambda to merge code on a timer to kick pipeline
* Updates created_at timestamp during resume build
* Determine cost via AWS Cost API lookup based on resource & hourly usage
* CloudFront + S3 setup

# Issues
* AWS CloudFront takes a long time to propagate
* AWS ACM has yearly limits (ticket has been opened)