## Server
To run a demo server start a new instance based on the CentOS AMI (ami-230b1b57) with the following USERDATA and make sure you assign an IAM role with read access to the given S3 bucket and port 8090 is accessable by the agents.

~~~
BUCKET=<name of the bucket>
~~~

Then download and run the [install script](https://gist.github.com/hoegertn/9296926) and configure the CloudConductor according to your needs.

## Agent
To run demo clients for your server start a new instance based on the CentOS AMI (ami-230b1b57) with the following USERDATA.

~~~
CLOUDCONDUCTOR_URL=<host and port of your CloudConsuctor EC2 instance>
TEMPLATE_NAME=<the template name>
~~~

Then download and run the [install script](https://gist.github.com/hoegertn/9296992).