Sample of various python scripting commands
------------------------------------------------
Install and check boto3

Install Boto3: `pip install boto3`

Check python version installed: `python --version`

Check pip version: `pip --version`

Enter python terminal: `python`

Check boto3 is installed: `import boto3` 

Check botocore is installed: `import botocore`

exit ptyton terminal: `exit`

enter root mode: `sudo su -`

run python script: `python list_s3_bucket_.py`

install aws cli: `sudo pip install awscli`

configure aws to provide confidential secret keys: `aws configure`

find connected user: `whoami`

find user home dir: `echo ${home}`


------------------------------------------------  

Scripting for listing S3 button in Boto3

vi list_s3_bucket.py

import boto3


s3_ob=boto3.resource('s3', aws_access_key_id="",aws_secret_access_key="")

for each_b in s3_ob.buckets.all();

   pring each_b.name

