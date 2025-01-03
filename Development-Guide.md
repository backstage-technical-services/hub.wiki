> [!IMPORTANT]
> Please make sure you have read the [main contribution guide](https://github.com/backstage-technical-services/hub/wiki/Contribution-Guide) first and are familiar with the [development workflow](https://github.com/backstage-technical-services/hub/wiki/Development-Workflow).
> 
> It would also be a good idea to familiarise yourself with [our tools](https://github.com/backstage-technical-services/hub/wiki/Our-Tools).

Before you start developing, please make sure you have the following set up on your computer.

> [!CAUTION]
> While it is possible to use all of these tools and work on the website on Windows, it is strongly recommended that you use a Linux VM or the Windows Subsystem for Linux in order to take advantage of the tooling we use to simplify some processes.

### Docker and Docker Compose

In order to run any auxiliary services (eg, the SMTP server and database) you will need to have [Docker installed](https://docs.docker.com/install), as well as [Docker Compose](https://docs.docker.com/compose/install).

It's recommended you are familiar with the following:

- [Images and containers](https://stackoverflow.com/a/23736802)
- [Running containers](https://docs.docker.com/engine/reference/commandline/container_run)
- [Executing commands in containers](https://docs.docker.com/engine/reference/commandline/container_exec)
- [Docker compose](https://docs.docker.com/compose)

If you want to learn more, Docker's has some very good documentation:

- [Docker](https://docs.docker.com/engine/reference/commandline/cli)
- [Docker Compose CLI](https://docs.docker.com/compose/reference)
- [Docker Compose Files](https://docs.docker.com/compose/compose-file)

### IDEs

At the heart of good development is a good IDE (Integrated Development Environment). There are many options but the ones we recommend are:

- [IntelliJ IDEA](https://www.jetbrains.com/idea/download) and [Webstorm](https://www.jetbrains.com/webstorm/download) by JetBrains. Students are able to get their entire suite for free if you provide proof of registration.
- [Visual Studio Code](https://code.visualstudio.com/download).

It's also recommended that you install a database management tool, to help with any testing and to back-up or restore data. If you're using a Jetbrains IDE you can either use the built-in database window or install [DataGrip](https://www.jetbrains.com/datagrip/download).

### SSH Key

You can follow [this guide](https://docs.github.com/en/github/authenticating-to-github/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent) to create an SSH key if you do not already have one, and [this guide](https://docs.github.com/en/github/authenticating-to-github/adding-a-new-ssh-key-to-your-github-account) to add it to your GitHub account.

### GPG Key

- Follow [this guide](https://docs.github.com/en/github/authenticating-to-github/generating-a-new-gpg-key) to create a new GPG key. Make sure it is RSA 4096.
- Follow [this guide](https://docs.github.com/en/github/authenticating-to-github/adding-a-new-gpg-key-to-your-github-account) to add it to GitHub
- You can sign a commit by using the `-S` flag
- You can configure git sign all commits for the current repository with

  ```sh
  $ git config commit.gpgsign true 
  ```
- You can configure git to sign all commits for all repositories with

  ```sh
  $ git config --global commit.gpgsign true
  ```

## Getting started

To get started, simply follow the relevant readme:

- [v4 Website](https://github.com/backstage-technical-services/website/blob/main/readme.md#installing)
- [Asset Database](https://github.com/backstage-technical-services/asset-database/blob/main/README.md)
- [terraform](https://github.com/backstage-technical-services/terraform/blob/main/README.md#-getting-started)

## Questions or need help?

If you have any questions or need help don't hesitate to ask in [Discord](https://github.com/backstage-technical-services/hub/wiki/Our-Tools#discord).
