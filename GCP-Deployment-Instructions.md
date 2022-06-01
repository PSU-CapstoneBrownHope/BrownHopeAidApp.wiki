These are instructions to deploy this repo on a VM running on GCP. (Potentially Outdated)
These instructions assume a basic understanding of the following technologies:
* Linux command line
* Git

### Create GCP project and VM
* Navigate to cloud.google.com and create an account if you don't have one
* Once you are logged in create a new project, unless you have one already
* Search for and click on "Compute Engine" using the search bar at the top
* Click `Enable` if this API is not yet present in your project
* Click `Create Instance`
* Choose a region that is closest to your target audience - `us-west1-b` is the most appropriate region for Brown Hope
* Choose whatever machine type you would like - a better machine will cost more but handle a greater load
* Under "Boot disk", click `Change` and select Ubuntu for your OS and 20.04 LTS for the version, and click `Select`
* Under "Firewall", allow HTTP and HTTPS traffic
* Click `Create`

### Configuring Instance
* Click the SSH button on your instance to connect to it
![image](https://user-images.githubusercontent.com/61202392/169169521-5d933d2d-1f19-4a97-9c20-d94a25583375.png)
* Install [Docker](https://docs.docker.com/engine/install/ubuntu/)
* Docker Compose should be installed with Docker, but if you have any troubles with it, try [installing it separately](https://docs.docker.com/compose/install/)
* `git clone` the repo
* `git checkout production` for the most recent stable version

### Reserving static IP
* In the GCP cloud console, use the search bar to select "VPC Networks"
* In the left side-bar select "IP adresses"
* Locate the entry for the VM you previously created
* Scroll all the way to the right and click `Reserve`
![image](https://user-images.githubusercontent.com/61202392/169169666-6590ad94-68fb-4393-b737-ddeda3fac419.png)
* Note this IP address, this will be used later in configuration

### Configuring the Code
* Create a file in back called `.env` and place the required environment variables inside:
  * AIRTABLE_API_KEY='API key for your AirTable account'
    * [How to find](https://support.airtable.com/hc/en-us/articles/219046777-How-do-I-get-my-API-key-)
  * BASE_ID='Base ID key for AirTable base'
    * [Info](https://support.airtable.com/hc/en-us/articles/4405741487383-Understanding-Airtable-IDs)
  * NOREPLY_EMAIL='Email address for authentication codes'
    * This should be an email account dedicated to sending authentication codes during user signup. It should probably not be your organization's standard support email. This account must allow "less secure sign-ons".
  * NOREPLY_PASS='Password for above email'
* Make sure values are enclosed in quotes
* Set `server` in `frontend/src/util/config.ts` to the external static IP of your GCP VM as a string, prefixed by `http://`

### Configuring nginx
* Make a new directory for nginx `/etc/nginx/sites-available/`
* Copy the `default` file from the top level of the repository into this new folder
* Change `server_name` in this file to the same public IP from GCP

### Reset
Before you run the software, `Reset` the instance to make sure the firewall rules take.
![image](https://user-images.githubusercontent.com/61202392/169169766-da392ab8-1e4b-443b-a353-5fde13ded137.png)

### Run
* In the top-level directory of the repo, run `sudo docker compose -f docker-compose.dev.yml up --build`
* It may take a few minutes before the site is served at the IP (make sure you are visiting the http version)

### Configure HTTPS
This is adapted from [this tutorial](https://mindsers.blog/post/https-using-nginx-certbot-docker/)
* Buy a domain or allocate a subdomain from your existing domain and point it to the static public IP you reserved
* While the software is running on the VM, run this command on the VM from the top level directory of the repo `sudo docker compose run --rm  certbot certonly --webroot --webroot-path /var/www/certbot/ -d yourdomainhere.org` making sure to insert your domain
* You should be prompted a few times and then presented with a success message about receiving certificates
* Stop the containers with `sudo docker compose down`
* Set `server` in `frontend/src/util/config.ts` to your domain, prefixed by `https://`
* Start them back up in production mode with `sudo docker compose up --build` **this is the command you should use to start the containers from now on**
* You should see the site served at your domain with a valid certificate

### Maintenance
* To shut down the software gracefully, run `sudo docker compose down`
* SSL certs need to be renewed **every 3 months**, to renew them, run this command in the top level directory of the repo `sudo docker compose run --rm certbot renew` or set up a cron job to do that for you (can be as often as you like, won't let you renew unless you are up for renewal)
* You can use `sudo docker compose ps` to see the status of the individual components (front, back, and nginx)
* If you don't always need the site running, you can save money by turning off the VM in GCP