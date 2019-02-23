Welcome to the resume wiki!

Plans to implement:

* Concurrency
* Multi-Region setup
* Route53 HA failover
* Leverage AWS Code* Terraform to create artifact pipeline for delivery
* Lambda to merge code on a timer to kick pipeline (updates created_at timestamp on resume on build)
* UI for Terraform log (include kill switch for region/vpc/ec2/etc to force failover)
* Determine cost via AWS Cost API lookup based on resource & hourly usage