Our Wordpress hosting provider, [WPEngine](https://wpengine.com), provides tools that support local development.

## Install and configure DevKit

### Prerequisites

- Install and start [Docker desktop](https://www.docker.com/products/docker-desktop)
- Install [Homebrew](https://docs.brew.sh/Installation) (MacOS only)

1. Install DevKit via Homebrew

        brew install wpengine/wpe-cli/wpe-cli

2. Configure DevKit with your WPEngine creds

        wpe setup

When prompted, enter the email associated with your WPEngine account. Also generate WPEngine API credentials at https://my.wpengine.com/api_access and enter them when prompted. 

## Clone and run dev site locally

1. Change to the directory on your machine that you want to download the repository to

        cd ~/git

2. Clone the dev site

        wpe clone orcidaboutdev

3. Move to the directory you just cloned and start the development server

        cd orcidaboutdev
        wpe start

The site should open automatically in your default browser at [http://orcidaboutdev.wpengine.com.test/](http://orcidaboutdev.wpengine.com.test/)

## Configure Git push integration

https://wpengine.com/git/

## Pushing/pulling code changes

### Pushing changes to WPEngine development site
**Always pull changes from the remote site before attempting to push!** To deploy your local code changes to our [WPEngine development site](http://orcidaboutdev.wpengine.com/), use git push:

    git push development master
    
### Pulling changes from WPEngine development site
To pull changes that others have made to our [WPEngine development site](http://orcidaboutdev.wpengine.com/), use git pull:

    git pull development master

If need to completely reset your local environment to match the WPEngine development site (this will delete any local code changes, but database changes will remain):

    git reset --hard development master

# Troubleshooting
## Resetting your password
Your local site can't send emails, so it's not possible to reset your password using the reset link in the UI. Instead, you can reset it using WP CLI and [One Time Login plugin](https://github.com/danielbachhuber/one-time-login):

    cd ~/git/orcidaboutdev
    wpe bash
    wp plugin install one-time-login --activate && wp user one-time-login <user>

