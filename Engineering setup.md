Welcome to the VidRoll Wiki!

#Repos
1. [platform](https://github.com/VidRoll/vidroll-platform) : front-end mobile browser player coupled with transcoding infrastructure
2. [api](https://github.com/VidRoll/api) : third party access
3. [tracking](https://github.com/VidRoll/vidroll-tracking) : elastic beanstalk infrastructure for analytics
4. [portal](https://github.com/VidRoll/vidroll-portal) : front-end for dashboard, self-serve platform
5. [lambda](https://github.com/VidRoll/lambda-functions) : repo of lambda functions

#Setup
1. [Signup](https://github.com/) for a github account
2. Request VidRoll repo access - email james@vidroll.com for Github account access
3. [Install git](https://help.github.com/articles/set-up-git/)
4. [Install AWS SDK CLI](http://docs.aws.amazon.com/cli/latest/userguide/cli-chap-getting-set-up.html
5. Request AWS account - email james@vidroll.com for AWS account access
6. [Global install (npm -g ...) Node-Lambda](https://github.com/RebelMail/node-lambda), used for Lambda development

#Deploy
1. Platform repo : pull repo, make changes and push via aws.push
2. API : [TBD]
3. Portal : pull repo, make changes and push via aws.push
4. Lambda : use node-lambda deploy