## Server
To run a demo server using the public AMI [](), start a new instance with the following USERDATA and make sure you assign an IAM role with read access to the given S3 bucket and port 8090 is accessable by the agents.

Userdata
~~~
BUCKET=<name of the bucket>
~~~

Then configure the CloudConductor according to your needs.

## Agent
To run demo clients for your server using the public AMI [](), start a new instance with the following USERDATA.

Userdata
~~~
CLOUDCONDUCTOR_URL=<host and port of your EC2 instance>
TEMPLATE_NAME=<the template name>
~~~
