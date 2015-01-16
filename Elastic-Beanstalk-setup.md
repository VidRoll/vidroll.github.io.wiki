# Vidroll Platform Elastic Beanstalk setup
1. Install AWS Elastic Beanstalk Command Line Tool: https://aws.amazon.com/code/6752709412171743
- Be sure to put the "eb" for your OS in your global path: 
/opt/AWS-eb/eb/linux/python2.7/eb
- To integrate with git, sudo this cmd while in your home directory:
AWSDevTools/Linux/AWSDevTools-RepositorySetup.sh
2. git clone the vidroll-platform repo
3. From that cloned directory root, run "eb init"
4. Enter your Access Key
5. Enter your Secret ID
6. Select 1) US East (Virginia)
7. Enter the application name: vidroll-platform
8. Enter the environment name (DON'T USE THE DEFAULT): vidroll-platform
- Select 1) WebServer::Standard::1.0
- Select 9) 64bit Amazon Linux 2014.09 v1.0.9 running Node.js
- Select 1) LoadBalanced
- Create an RDS DB Instance? [y/n]: n 
- Select 4) aws-elasticbeanstalk-ec2-role
9. You must git commit any changes that you want to deploy to EB. (don't NEED to git push)
10 . To deploy to EB: git aws.push
11. Cross your fingers and tap your heels twice... your code should be now deployed with status:
- Updating the AWS Elastic Beanstalk environment vidroll-platform...
Environment update initiated successfully.
