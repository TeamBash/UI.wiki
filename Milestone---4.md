***Milestone 4***

In our architecture, runWeatherForecast is the microservice that actually does the forecast. Therefore keeping that in mind, we have extended the runWeatherForecast microservice to do asynchronous job submissions to the Mesos cluster.
We are using the Apache aurora thrift client to communicate with the Mesos cluster to do that.
Also, we have changed the code to remove the previous randomization we had.
With Milestone 4 the following is the events that are happening:

1. As soon as the user logs into the UI, he will have the option to submit a job.
2. As soon as he submits the job to the mesos cluster using submit button, he will see a message “Job Submitted”.
3. At this point, there will be a link called “GetJobDetails” will show up. Once the user decided to click it, it will then redirect the user to another page which will show all the jobs the user has ever submitted, with their status and the result.
4. In order to view the result, the user will just have to click on the link and it begin downloading.
5. There is an option to restart the job again at this point.


For milestone 4, The APIGateway and RunWeatherForecast have been developed on the develop branch, as our master branch had the milestone 3 code and it wasn’t graded yet.