# Project 03: Nginx Web Server Installation and Configuration

## 1. Project Overview

This project demonstrates how to install, configure, manage and troubleshoot the Nginx web server on an Ubuntu Linux server.

The project involved deploying a custom HTML website, configuring an Nginx server block, managing the Nginx service using systemd, and examining server logs to monitor incoming requests and identify errors.

## 2. Business Scenario

A company needs to host its website on a Linux server. As the Linux System Administrator, I was responsible for:

- Installing and configuring Nginx.
- Creating a directory to host the company's website.
- Deploying a custom HTML page.
- Configuring Nginx to serve the website.
- Ensuring the web server starts automatically after a system reboot.
- Testing website availability.
- Monitoring access and error logs.
- Troubleshooting configuration errors.

## 3. Environment and Tools

| Component | Description |
|---|---|
| Operating System | Ubuntu Linux |
| Server | AWS EC2 |
| Web Server | Nginx |
| Web Protocol | HTTP |
| Port | TCP 80 |
| Configuration | Nginx server blocks |
| Service Management | systemd |
| Testing Tools | curl, nginx -t |
| Log Management | Nginx access and error logs |

## 4. Implementation

### Step 1: Update the package repository

Updated the Ubuntu package index:

```bash
sudo apt update
```

### Step 2: Install Nginx

```bash
sudo apt install nginx -y
```

Verified the installation:

```bash
nginx -v
```

Checked the service:

```bash
sudo systemctl status nginx
```

### Step 3: Create the website directory

```bash
sudo mkdir -p /var/www/company-site
```

Created the website's homepage:

```bash
sudo nano /var/www/company-site/index.html
```

The page contained a company welcome message and information about the server hosting the website.

### Step 4: Configure ownership and permissions

```bash
sudo chown -R www-data:www-data /var/www/company-site
sudo chmod -R 755 /var/www/company-site
```

The `www-data` account is commonly used by Nginx worker processes on Ubuntu.

The permissions allow the web server to read the website files.

### Step 5: Configure an Nginx server block

Created a custom configuration file:

```bash
sudo nano /etc/nginx/sites-available/company-site
```

Configuration:

```nginx
server {
    listen 80;
    listen [::]:80;

    server_name _;

    root /var/www/company-site;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

**Configuration explanation:**

- `listen 80`: Listens for HTTP requests on port 80.
- `server_name _`: Provides a catch-all server name.
- `root`: Specifies the website's document root.
- `index`: Defines the default homepage.
- `location /`: Defines how incoming requests are handled.
- `try_files`: Checks whether the requested file exists and returns a 404 response if it does not.

### Step 6: Enable the website

Created a symbolic link to enable the configuration:

```bash
sudo ln -s /etc/nginx/sites-available/company-site /etc/nginx/sites-enabled/
```

Removed the default website configuration:

```bash
sudo rm /etc/nginx/sites-enabled/default
```

### Step 7: Test and reload Nginx

Checked the configuration for syntax errors:

```bash
sudo nginx -t
```

After a successful test, reloaded Nginx:

```bash
sudo systemctl reload nginx
```

### Step 8: Enable automatic startup

Configured Nginx to start automatically when the server boots:

```bash
sudo systemctl enable nginx
```

Verified:

```bash
sudo systemctl is-enabled nginx
```

## 5. Testing and Verification

The following commands were used to verify the deployment:

**Test 1: Check Nginx configuration**

```bash
sudo nginx -t
```

Expected result: Configuration syntax is successful.

**Test 2: Test the website locally**

```bash
curl http://localhost
```

Expected result: The custom HTML page is returned.

**Test 3: Check the HTTP response**

```bash
curl -I http://localhost
```

Expected result: HTTP 200 OK.

**Test 4: Check service status**

```bash
sudo systemctl status nginx
```

Expected result: Nginx is active and running.

**Test 5: Check listening ports**

```bash
sudo ss -tulpn | grep ':80'
```

Expected result: Nginx is listening on port 80.

## 6. Log Monitoring and Troubleshooting

Nginx maintains logs that help administrators monitor website activity and investigate problems.

**Access log:**

```bash
sudo tail -n 10 /var/log/nginx/access.log
```

Records incoming requests, client information and HTTP response codes.

**Error log:**

```bash
sudo tail -n 10 /var/log/nginx/error.log
```

Records errors encountered by Nginx.

**Monitor requests in real time:**

```bash
sudo tail -f /var/log/nginx/access.log
```

### Configuration error simulation

A configuration error was deliberately introduced to understand how Nginx handles invalid directives.

The configuration was tested using:

```bash
sudo nginx -t
```

After identifying and correcting the invalid directive, the configuration was tested again before reloading the service.

This demonstrated the importance of validating configuration files before applying changes to a running production service.

## 7. Important Nginx Service Commands

| Command | Purpose |
|---|---|
| `sudo systemctl start nginx` | Start Nginx |
| `sudo systemctl stop nginx` | Stop Nginx |
| `sudo systemctl restart nginx` | Restart Nginx |
| `sudo systemctl reload nginx` | Reload configuration |
| `sudo systemctl status nginx` | Check service status |
| `sudo systemctl enable nginx` | Enable automatic startup |
| `sudo systemctl disable nginx` | Disable automatic startup |

## 8. Skills Demonstrated

Through this project, I practised:

- Linux package management using APT.
- Installing and managing web server software.
- Linux file ownership and permissions.
- Nginx configuration and server blocks.
- Symbolic links and configuration management.
- Linux service management using systemd.
- HTTP testing using curl.
- Port and network socket inspection.
- Log monitoring and troubleshooting.
- Basic website deployment on AWS EC2.

## 9. Evidence and Screenshots

Screenshots documenting the implementation and testing are stored in the `screenshots/` directory.

Suggested evidence:

1. Nginx installation and version.
2. Custom website HTML file.
3. Nginx server-block configuration.
4. Successful Nginx configuration test.
5. Website HTTP response.
6. Nginx service status.
7. Access log showing incoming requests.
8. Configuration error detection and correction.

## 10. Conclusion

This project provided practical experience in deploying and managing a web server on Ubuntu Linux.

It strengthened my understanding of Nginx configuration, Linux permissions, systemd service management, HTTP requests, log monitoring and troubleshooting.

These are important skills for Linux System Administration, DevOps and Site Reliability Engineering roles.
