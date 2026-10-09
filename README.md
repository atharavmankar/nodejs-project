# Deploy a Node.js Application from GitHub to AWS EC2

This guide explains how to clone a Node.js project from GitHub onto an
AWS EC2 instance, install dependencies, run the application, and access
it in a browser.

> **Example environment:** Amazon Linux 2023, a public GitHub
> repository, and a Node.js app listening on port `3000`. Adjust
> commands for your EC2 operating system and your application's entry
> point.

## Table of Contents

-   [Deployment Architecture](#deployment-architecture)
-   [Prerequisites](#prerequisites)
-   [1. Connect to EC2](#1-connect-to-ec2)
-   [2. Install Git and Node.js](#2-install-git-and-nodejs)
-   [3. Create an Application
    Directory](#3-create-an-application-directory)
-   [4. Clone the GitHub Repository](#4-clone-the-github-repository)
-   [5. Install Dependencies](#5-install-dependencies)
-   [6. Run the Node.js Application](#6-run-the-nodejs-application)
-   [7. Configure the EC2 Security
    Group](#7-configure-the-ec2-security-group)
-   [8. Access the Application](#8-access-the-application)
-   [9. Keep the App Running with PM2](#9-keep-the-app-running-with-pm2)
-   [10. Useful PM2 Commands](#10-useful-pm2-commands)
-   [Troubleshooting](#troubleshooting)
-   [Security Notes](#security-notes)

## Deployment Architecture

``` mermaid
flowchart TD
    GH[GitHub Repository<br/>Node.js source code]
    EC2[AWS EC2 Linux Instance]
    DIR[Application Directory<br/>/home/ec2-user/myapp]
    APP[Node.js Application<br/>Port 3000]
    PM2[PM2 Process Manager]
    SG[EC2 Security Group]
    B[Web Browser]

    GH -->|git clone / git pull| DIR
    DIR --> APP
    PM2 -. manages .-> APP
    B -->|HTTP :3000| SG
    SG --> APP
    APP --> B
    EC2 --- DIR
```

**Flow:** GitHub stores the code; EC2 hosts the project; Node.js runs
the application; PM2 can manage the process; the browser accesses the
app through the EC2 public IP and configured port.

## Prerequisites

-   An AWS account and a running EC2 instance.
-   A public IPv4 address or a configured domain name.
-   SSH key access or EC2 Instance Connect.
-   A GitHub repository containing your Node.js application.
-   An inbound security-group rule for the port you intend to use.
-   A project `package.json` with dependencies and, preferably, a
    `start` script.

## 1. Connect to EC2

### Option A: EC2 Instance Connect

1.  Open **AWS Console → EC2 → Instances**.
2.  Select your instance.
3.  Choose **Connect → EC2 Instance Connect**.

### Option B: SSH from your Mac

``` bash
ssh -i ~/Downloads/mykey.pem ec2-user@YOUR_EC2_PUBLIC_IP
```

Replace `mykey.pem` with your key filename and `YOUR_EC2_PUBLIC_IP` with
the instance's public IPv4 address. Amazon Linux commonly uses
`ec2-user`; Ubuntu commonly uses `ubuntu`.

## 2. Install Git and Node.js

For **Amazon Linux 2023**:

``` bash
sudo dnf update -y
sudo dnf install -y git nodejs npm
```

Verify the tools:

``` bash
git --version
node -v
npm -v
```

If these packages do not provide a Node.js version compatible with your
project, install a supported Node.js release using an appropriate
installation method for your operating system.

## 3. Create an Application Directory

Keep your application files separate from the Node.js installation
files. For example:

``` bash
mkdir -p ~/myapp
cd ~/myapp
```

The project directory will be `/home/ec2-user/myapp` when the login user
is `ec2-user`.

## 4. Clone the GitHub Repository

For a public repository:

``` bash
git clone https://github.com/USERNAME/REPOSITORY.git .
```

Replace `USERNAME` and `REPOSITORY` with your GitHub account and
repository name. The final `.` clones the repository into the current
directory.

Check the files:

``` bash
ls -la
```

Typical files may include:

``` text
myapp/
├── package.json
├── package-lock.json
├── server.js
└── other project files
```

Your project's actual entry file might instead be `app.js`, `index.js`,
or another filename.

For a private repository, configure GitHub authentication using SSH or a
suitable token. Do not put access tokens directly into repository URLs
or commit them to Git.

## 5. Install Dependencies

From the project directory:

``` bash
cd ~/myapp
npm install
```

Review the package scripts:

``` bash
cat package.json
```

If the repository has a valid lockfile and you want a reproducible
production install, `npm ci` can be used instead of `npm install`.

## 6. Run the Node.js Application

If `package.json` defines a `start` script:

``` bash
npm start
```

Otherwise, run the actual entry file, for example:

``` bash
node server.js
```

Use the correct command for your project. For direct access through the
EC2 public IP, the app should listen on an externally reachable
interface such as `0.0.0.0` and on the expected port.

Example Express server for reference only:

``` javascript
const express = require("express");
const app = express();

app.get("/", (req, res) => {
  res.send("Node.js application is running on EC2!");
});

const port = process.env.PORT || 3000;
app.listen(port, "0.0.0.0", () => {
  console.log(`Server running on port ${port}`);
});
```

Do not replace your existing application code with this example unless
you are creating a new Express app.

## 7. Configure the EC2 Security Group

To access the app directly on port `3000`:

1.  Open **EC2 → Instances** and select your instance.
2.  Open the **Security** tab.
3.  Select the attached security group.
4.  Choose **Edit inbound rules → Add rule**.
5.  Add a rule with:
    -   **Type:** Custom TCP
    -   **Port range:** `3000`
    -   **Source:** My IP for personal testing, or another narrowly
        scoped source that is appropriate for your users.
6.  Save the rule.

Do not expose port `3000` to the entire internet unless that is intended
and appropriate. For production, it is common to use Nginx as a reverse
proxy and expose ports `80` and `443` instead.

## 8. Access the Application

Find the instance's **Public IPv4 address** in the EC2 console and open
this URL:

``` text
http://YOUR_EC2_PUBLIC_IP:3000
```

Replace the placeholder with the actual IP address. The app must be
running, listening on the correct interface and port, and allowed by the
security group and network configuration.

## 9. Keep the App Running with PM2

Running `npm start` directly in an SSH session is useful for testing,
but the process may stop when the session ends. PM2 is a process manager
that can keep the application running and restart it if it crashes.

Install PM2:

``` bash
sudo npm install -g pm2
```

Start the app using the `start` script:

``` bash
cd ~/myapp
pm2 start npm --name myapp -- start
```

Alternatively, if the app's entry point is `server.js`:

``` bash
pm2 start server.js --name myapp
```

Check status and save the process list:

``` bash
pm2 status
pm2 save
```

To configure PM2 to start on system reboot:

``` bash
pm2 startup
```

PM2 prints a command that you must copy and run. Then save the process
list again:

``` bash
pm2 save
```

## 10. Useful PM2 Commands

  Command               Purpose
  --------------------- -----------------------------------
  `pm2 status`          Show managed processes
  `pm2 logs myapp`      View app logs
  `pm2 restart myapp`   Restart the app
  `pm2 stop myapp`      Stop the app
  `pm2 delete myapp`    Remove it from PM2's process list
  `pm2 save`            Save the current process list

PM2 manages the running process; it does not automatically pull new code
from GitHub. After updating the code, pull the changes, install any
changed dependencies, and restart the application.


## Application Output

The screenshot below shows the deployed Node.js application opened in Chrome using the EC2 public IPv4 address on port `3000`. The page displays the message: “Hiii from jenkins, added webhook, we are from 18 May Devops batch”.

![Node.js application output on AWS EC2](screenshots/nodejs-ec2-output.png)

## Troubleshooting

### The browser cannot connect

-   Confirm the application is running: `pm2 status` or inspect the
    terminal output.
-   Check the app's logs: `pm2 logs myapp`.
-   Confirm the app listens on port `3000` and on `0.0.0.0`, not only
    `127.0.0.1`.
-   Confirm the EC2 security group allows inbound traffic on the correct
    port.
-   Confirm you are using the current public IPv4 address.
-   Check host firewall rules and network ACLs if applicable.

### Port 3000 is already in use

Check listening ports:

``` bash
sudo ss -ltnp | grep ':3000'
```

Stop or reconfigure the process that owns the port, or configure your
app to use a different port.

### `npm start` fails

-   Check `package.json` for a `start` script.
-   Run `npm install`.
-   Check the Node.js version with `node -v`.
-   Read the full error message and application logs.

### Git clone fails

-   Confirm the repository URL is correct.
-   Confirm the repository is public or that your EC2 environment has
    access to the private repository.
-   For private repositories, configure authentication securely.

## Security Notes

-   Restrict SSH access (port `22`) to trusted IP addresses where
    possible.
-   Use HTTPS and a reverse proxy for public production applications.
-   Do not commit `.env` files, passwords, API keys, or private keys.
-   Keep Node.js, dependencies, and the operating system updated.
-   Run the app as a non-root user whenever practical.
-   Use the minimum network access needed for your application.

## License

Add a license if you plan to distribute this project publicly.
