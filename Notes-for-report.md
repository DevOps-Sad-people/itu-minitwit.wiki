# Evolution and refactoring
Finishing a sprint and adding a new feature 
- [ ] ELK logging resource heavy + too many fields + all fields were indexed
- [ ] Filebeat on all swarm nodes
- [ ] Logging deployment: put config images in
- [ ] scp files onto server and then deployment (Discuss ups/downs)
- [ ] Migrating from SQLite to PostgreSQL
- [ ] Docker Swarm networking problem.
- [ ] Docker compose versioning problem (moving to stack)

# Operation
Keep the system running
- [ ] Large amount of features cloging up in staging (Impossible to migrate to production)
- [ ] Database logical replication resulting in db crash
- [ ] Log overflow problem. Access denied to machine. Massive clutch
- [ ] Backup strategy (cron job every three hours)

# Maintenance
Keep system up to date and fix bugs 
- [ ] Stale ReadMe.md throughout project
- [ ] Returning wrong statuscode (Misalignment with simulation)
- [ ] Upgrading to NGINX, setting up ufw, moving to domain
- [ ] Simulator IP protection stopped sim access (causing errors)


# Reflect and describe what was the "DevOps" style of your work.
- [ ] Reflect on the workflow. Extensive Friday meeting. Split work into three groups
- [ ] Development environemnt: local => branch => staging => production
- [ ] Repo settings. Workflows on merge. Require 1 team member on pull requests.
- [ ] Running simulator in workflows

# Discuss in report
- [ ] Terraform
- [ ] Problem with E2E testing. Selenium caused problems, clutch playwright
- [ ] Database hack (in the beginning)
- [ ] Optimal architecture vs. current architecture. (A lot of pressure on manager)
- [ ] Thoughts on using Ruby+Sinatra
- [ ] Thoughts on using AI (Maybe some thoughts on which chatbot proved the most effective). What workflows did we use. Understanding configuration files using AI.

other then that we did great :)