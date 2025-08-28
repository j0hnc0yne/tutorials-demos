# ECS Demo

This will walk through how to build and deploy a demo app using Node.js in AWS ECS Fargate in a sandbox environment using the Web Console and some CLI commands launched using EC2 Connect.

## Instructions

Log into Pluralsight then visit [Hands-on Cloud Sandboxes](https://app.pluralsight.com/hands-on/playground/cloud-sandboxes) and click the 'Open Sandbox' in the AWS Sandbox section.


1. Launch an EC2 instance using the free tier micro size with Amazon Linux using all the default settings, call it `build-server`, and don't create any ssh-key since you can use EC2 connect from a browser easily.

2. After connecting, install Docker

```bash
sudo yum install -y docker
```

3. Start the docker service

```bash
sudo service docker start
```

4. Add ec2-user to docker group

```bash
sudo usermod -a -G docker ec2-user
```

5. Exit the instance and reconnect, then confirm docker works

```bash
docker ps
```

6. Time to build a node app, first install NVM
```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash`
```

7. Load nvm
```bash
source ~/.bashrc
```

8. Install latest Node version
```bash
nvm install --lts
```

9. If you want to test if it works, run this:

```bash
node -e "console.log('Running Node.js ' + process.version)"
```

10. Create a new npm project, give it a name like `demo-server` and accept all defaults 
```bash
npm init
```

11. Install express
```bash
npm install express
```

12. Create index.js to host the server

```bash
cat <<EOF > index.js
const express = require("express");
const app = express();
app.use(express.json());
app.listen(8080, () => {
    console.log("App up and running");
});
app.get("/health", (req, res) => {
    res.json({ healthy: true });
});
app.get("/", (req, res) => {
    console.log("Incoming request");
    res.send("🚀");
});
EOF
```

13. Create a Dockerfile to build the image
```bash
cat <<EOF > Dockerfile
FROM node:22-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
EXPOSE 8080
CMD ["node", "index.js"]
EOF
```

14. Build the container image

```bash
docker build -t demo-server .
```

15. Verify the image has been created and stored locally

```bash
docker images
```

16. In the AWS console, goto Amazon ECR -> Create private repository
    Give the repo a name, eg  `demo-server` and accept all the default settings

17. Configure aws creds on the server (this are given when you create the sandbox)

```bash
aws configure
```

18. Go into the private repo and click the 'View Push commands' button to view the commands, you will then run the following commands as examples

```bash
aws ecr get-login-password --region us-east-1 | docker login .....

docker tag demo-server:latest xxxxxx.dkr.ecr.us-east-1.amazonaws.com/demo-server:latest

docker push xxxxxx.dkr.ecr.us-east-1.amazonaws.com/jcoyne/demo-server:latest
```

19. Create ECS Cluster, selecting the Launch type 'AWS Fargate' option

20. From Left Hande Nav -> Task definitions

21. Click 'Create New Task definition'
    Give it a name, eg `demo-server`
    Accept all the defaults
    Container 1 details:
      - enter a name, eg `demo-server`
      - Image URI, copy from the image you pushed to repo, eg `xxxxxxxx.dkr.ecr.us-east-1.amazonaws.com/jcoyne/demo-server:latest`
    Click Create Task definition

22. Next deploy task as a service, click 'Deploy -> Create service'
    Under compute configuration, select 'Launch Type' and ensure FARGATE is selected 
    Under load balancing, check 'Use load balancing' select ALB give it a name, eg demo-lb
    use the 8080:8080 port option for container select list 
    Add target group name, eg 'demo-group'
    Click 'create'

23. Last thing to do is enable traffic from internet, Find the LB settings in EC2->Load Balancers
    Go to security tab -> Security Groups and click on the SG
    Under inbound rules, click Edit inbound rules
    Add new rule for Type: HTTP with source of 0.0.0.0/O CIDR Block

24. Now grab the DNS Name from the LB and hit it!

```bash
curl http://demo-service-lb-1409144616.us-east-1.elb.amazonaws.com
🚀
```
