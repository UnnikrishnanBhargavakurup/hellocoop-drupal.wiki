This guide provides step-by-step instructions to install DDEV, configure it for the Hellocoop-Drupal project, and run unit tests.

## Prerequisites

- Ensure Docker is installed and running on your machine.
- Have `git` installed to clone repositories.

## Install DDEV

Follow the official DDEV installation guide for detailed instructions: [[DDEV Installation Guide](https://ddev.readthedocs.io/en/stable/users/install/ddev-installation/)](https://ddev.readthedocs.io/en/stable/users/install/ddev-installation/).

### Quick Installation for Ubuntu:

```bash
sudo apt update && sudo apt install -y ddev
```

## Clone the Hellocoop-Drupal Repository

Clone the project repository using the following command:

```bash
git clone git@github.com:UnnikrishnanBhargavakurup/hellocoop-drupal.git
```

Navigate to the project directory:

```bash
cd hellocoop-drupal
```

## Configure DDEV for the Project

Run the following commands to configure DDEV:

1. Set up the project with Drupal settings:

    ```bash
    ddev config --project-type=drupal --docroot=web --php-version=8.3 --corepack-enable --project-name=hellocoop
    ```

2. Add the Drupal contrib add-on:

    ```bash
    ddev add-on get ddev/ddev-drupal-contrib
    ```

3. Run additional setup commands:

    ```bash
    ddev poser
    ddev symlink-project
    ddev config --update
    ```

4. Start DDEV:

    ```bash
    ddev start
    ```

## Run Unit Tests Using DDEV

To run unit tests, execute the following command:

```bash
ddev phpunit
```
