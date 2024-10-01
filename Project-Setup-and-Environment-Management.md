This documentation provides instructions for managing environment variables and Docker containers, with secure handling of sensitive information.

**Prerequisites**
: Ensure the following are installed

* **AWS CLI**: For retrieving secure credentials from AWS S3. 
[AWS CLI Installation Guide](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)
* **AWS Configure**: To access AWS resources, need AWS Credentials.
[AWS Credentials Guide](https://docs.aws.amazon.com/cli/latest/reference/configure/)
* **Docker**: For managing and running Docker containers.
[Docker Installation Guide](https://docs.docker.com/compose/install/)
* **GPG (GNU Privacy Guard)**: To decrypt .env.gpg files using a passphrase.[GPG Installation Guide](https://www.gnupg.org/(en)/download/index.html)


***

**Script Overview**
:This script automates several tasks

1. **Decrypts** the .env.gpg file to generate a .env file.
2. **Downloads** the passphrase from AWS S3 if it's missing.
3. **Stops** any running Docker containers named backend or frontend.
4. **Builds** and **starts** the Docker containers using **docker-compose.dev.yaml**.


***

## # **YOU ONLY RUN TEH SCRIPT**
 : After the necessary installation and setup, please run command in home directory

`./run`