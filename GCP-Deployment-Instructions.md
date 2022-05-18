These are instructions to deploy this repo on a VM running on GCP. (Potentially Outdated)
These instructions assume a basic understanding of the following technologies:
* Linux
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
* Install [Docker](https://docs.docker.com/engine/install/ubuntu/)
* Docker Compose should be installed with Docker, but if you have any troubles with it, try [installing it separately](https://docs.docker.com/compose/install/)
* `git clone` the repo

### Configuring the Code
* Create a file in back called `.env` and place the required environment variables inside:
  * AIRTABLE_API_KEY='API key for your AirTable account'
    * [How to find](https://support.airtable.com/hc/en-us/articles/219046777-How-do-I-get-my-API-key-)
  * BASE_ID='Base ID key for AirTable base'
    * [Info](https://support.airtable.com/hc/en-us/articles/4405741487383-Understanding-Airtable-IDs)
  * NOREPLY_EMAIL='Email address for authentication codes'
  * NOREPLY_PASS='Password for above email'
* Make sure values are enclosed in quotes
* Set `server` in `front/src/util/config.ts` to the external IP of your GCP VM as a string
  * This can be found in the "Network Interfaces" section of the overview of this instance in GCP

### Configuring nginx
* Navigate to the Ubuntu /etc directory e.g. `cd && cd ../../etc`
* Make a new directory for nginx `sudo mkdir nginx && sudo mkdir nginx/sites-available`
* Open `default` in that folder `sudo vim nginx/sites-available/default`
* Paste in the contents of `nginx_sample.txt` from the top-level directory of the repo
* Change `server_name` to the same public IP from GCP

### Reset
Before you run the software, `Reset` the instance to make sure the firewall rules take.

### Run
* In the top-level directory of the repo, run `sudo docker compose up --build`
* It may take a few minutes before the site is served at the IP
* A static IP may be reserved under the VPC network product in the sidebar if desired
