**Welcome to the Weather Forecast Application wiki!**

***

**Intro:** In this structure, we have created an organization for our application and each micro-service is maintained as an repo within the organization.

1. All the code for all the micro-services has been merged onto to the master branch. There fore to deploy the services, we have to build master.
2. The UI, API Gateway and Registry services will be deployed to the TeamBash-test EC2 instance on the US-west-2 region of the AWS.
3. We have scaled the other five micro-services to three EC2 instances namely: TeamBash-test2, TeamBash-Test3 and TeamBash-test4 on the US-east-2 and US-west-1 regions of the AWS.
4. We have maintained corresponding s3 buckets and code deploy applications for those regions to deploy.

***

***Testing:*** Inorder to test our application, please use this [link](http://ec2-52-25-123-69.us-west-2.compute.amazonaws.com:9001/home/) to display the initial login screen of our application. 

***Implementation Details:*** We have integrated the Zookeeper with our existing APIGateway service. As soon as the any micro-service is deployed, it registers itself with the zookeeper server first and then the actual micro-service starts executing. We have set up the zookeeper servers in each of those three EC2-instances to which we have scaled up our services to. These zoo servers are set up to keep track of the micro-services across EC2 instances, as in the being multi server zookeeper, the Zookeeper servers on each EC2-instance will be talking to the other Zookeeper servers on other EC2-instances at all times. So any change to one server, will be reflected in all the other servers as well. For Load Balancing we are implementing the round robin approach.

***Note:*** All our code has been tested. And since we are implementing zookeeper for service discovery, if any our scaled up micro-service goes down APIGateway re routes the request to available micro-service instance. So at any given point of time if you notice a ***code: 500*** error status, this means the Registry/APIGateway is down. Please restart registry and then APIGateway. Usually, the issue is with registry not being up, if it doesn't fix it, try restarting the APIGateway service as well. It should bring back the application to working status.
