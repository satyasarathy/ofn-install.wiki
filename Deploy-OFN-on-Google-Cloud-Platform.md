# Ansible Deployment On GCP Compute Engine

This wiki is a reference to deploy OFN on Google Cloud Platform (**GCP**) using Ansible. There are certain steps required for Ansible to connect with Google Cloud Platform, these are detailed below.

## Update/ sync with origin openfoodfoundation/ofn-install
1. Clone your fork [ofn-install](https://github.com/satyasarathy/ofn-install).
1. Be in folder `cd ofn-install`
1. Check the upstream `git remote -v`
1. If you have not created before any upstream then you will not see `git@github.com:openfoodfoundation/ofn-install.git`
1. If you did not create the upstream, create upstream using `git remote add upstream git@github.com:openfoodfoundation/ofn-install.git`
1. Verify the new upstream repository you've specified for your fork using `git remote -v`, you should see:
   ```
   origin	git@github.com:satyasarathy/ofn-install.git (fetch)
   origin	git@github.com:satyasarathy/ofn-install.git (push)
   upstream	git@github.com:openfoodfoundation/ofn-install.git (fetch)
   upstream	git@github.com:openfoodfoundation/ofn-install.git (push)
   ```
1. Fetch the branches and their respective commits from the upstream repository, `git fetch upstream`
1. Check out your fork's local default branch - in this case, we use `master`, `git checkout master`
1. Merge the changes from the upstream default branch - in this case, `upstream/master` - into your local default branch. This brings your fork's default branch into sync with the upstream repository, without losing your local changes, `git merge upstream/master`
1. Syncing your fork only updates your local copy of the repository. To update your fork on GitHub.com, you must push your changes. Commit any updates and push your changes.

## Pre-requisites

1. Clone your fork [ofn-install](https://github.com/satyasarathy/ofn-install).
1. Sync your fork with the latest using the above steps.
1. Be in folder `cd ofn-install`
1. Domain created on [Google Domains](https://domains.google.com)
1. Account to access [Google Could Console](https://console.cloud.google.com)
1. Install and setup [gCloud SDK](https://cloud.google.com/sdk/install) on your local machine to remotely interact with Google Cloud. Install latest Google Cloud SDK on Mac using below commands
    ```bash
    curl https://sdk.cloud.google.com | bash
    exec -l $SHELL
    gcloud init
    ```
1. For gcloud, the interactive shell is a part of the Alpha component. This has the contextual help as well as smart auto-complete/auto-suggest features.
    ```bash
    gcloud components install alpha
    gcloud cloud-shell ssh
    ```

## Setup Project on Google Cloud Console

Login [Google Could Console](https://console.cloud.google.com).
1. Create a project.
1. Add a new service account to the project on the IAM & admin ⇒ Service accounts tab.
1. Grant the new service account permission to the ‘Compute Admin’ Role, within the project, using the Role drop-down menu.
1. Create a private key for the service account, on the IAM & admin ⇒ Service accounts tab. This private key contains the credentials for the service account. Choose the JSON key type. Download the private key JSON file and place it in a safe location, accessible to Ansible. This file contains the service account’s credentials used to programmatically access GCP and administer compute resources through Ansible.
1. Create an SSH public/private key pair. The SSH key will be used to programmatically access the GCE VM. Creating a separate key pair allows you to limit its use to just the new GCP project. On a Mac, you can use the following commands to create a new key pair and copy the public key to the clipboard. Create keys for users `openfoodnetwork`, `ofn-admin` and the GCP project user/ owner.

    ```bash
    ssh-keygen -t rsa -f ~/.ssh/openfoodnetwork -C openfoodnetwork
    cat ~/.ssh/openfoodnetwork.pub | pbcopy

    ssh-keygen -t rsa -f ~/.ssh/ofn-admin -C ofn-admin
    cat ~/.ssh/ofn-admin.pub | pbcopy
    ```

## Create VM Instance on GCP

1. Use Ubuntu 18.4 version, Ubuntu 20 gives error.
1. Create a VM instance under the above project, follow [quickstart-linux](https://cloud.google.com/compute/docs/quickstart-linux)
1. Using the gcloud CLI tool or Google Cloud Console, we should be able to view our newly provisioned resources on GCP using the Compute Engine ⇒ VM instances ⇒ Details tab.
1. Next, examine the Network interface details tab. Here we see details about the network and subnetwork our VM is running within. We see the internal and external IP addresses of the VM. We also see the firewall rules, including our new rule, allowing TCP ingress traffic on port 80.
1. Add your new public keys contents (created above) to the this project, on the Compute Engine ⇒ Metadata ⇒ SSH Keys tab.
1. Describe project with all valid ssh keys
    ```bash
    gcloud compute project-info describe
    ```
1. Another way to add metadata list in to gcloud, copy all the ssh keys and create a local file `/ofn-install/ssh_keys`
    ```bash
    gcloud compute project-info add-metadata --metadata-from-file ssh-keys=./ssh_keys
    ```
1. Update local ~/.ssh to reflect the gcloud ssh keys, [config_ssh](https://cloud.google.com/sdk/gcloud/reference/compute/config-ssh)
    ```bash
    gcloud compute config-ssh
    ```
    E.g. `ssh ofn-india-instance.asia-south2-a.ofn-india`
1. Now you can connect to the gcloud vm instance from your local laptop
    ```bash
    ssh {{user_with_access_GCP}}@{{vm_external_ip}}
    ```
    E.g. `ssh -i ~/.ssh/ofn-admin ofn-admin@34.131.113.154`
    ```bash
    gcloud compute ssh {{user_with_access_GCP}}@{{vm_external_ip}}
    ```
1. By default GCP Ubuntu installs nginx 1.10, login the vm instance using ssh and manually delete nginx, use below commands.
    ```bash
    sudo apt-get purge nginx nginx-common
    sudo apt-get autoremove
    ```

## Connect GCP VM instance with Google Domain
Setup DNS to point your domain to this vm instance, go to [reference](https://github.com/satyasarathy/ofn-install/wiki/References) page to learn more.

### Google Domains Default Name servers
- Visit [domain](https://domains.google.com/registrar/openfoodindia.org/dns) and add A record with the IP of the gcloud vm instance (34.131.113.154).
- Add CNAME records for www. and about.

### Google Domains Custom Name servers
- You can create [zone](https://console.cloud.google.com/net-services/dns/zones?project=ofn-india) under Cloud DNS and the name servers created here can then be updated in google domains custom name servers section.
- To find out the name servers run the command `gcloud dns managed-zones describe ofn-india-zone`. Use these name servers to update your domain [DNS](https://cloud.google.com/dns/docs/update-name-servers)

## Setup Ansible

1. Configure Ansible [refer here](https://github.com/openfoodfoundation/ofn-install/wiki/Configuration). Ensure roles are created and `inventory/host_vars/openfoodindia.org/secrets.yml` is created.
1. Be inside the folder `ofn-install`.
1. For new installation run `bin/setup` or `ansible-galaxy install -r bin/requirements.yml`, else you will face roles missing errors.
1. You will need to install additional two packages `requests` and `google-auth` in order to gather information about GCP-based hosts.

    ```bash
    pip install requests google-auth
    ```
1. Ansible configuration file `ansible.cfg` contains the location of the project’s roles and inventory. The file also contains two configuration items associated with an SSH key pair, which we just created above.

    ```actionscript3
    [defaults]
    host_key_checking = False
    roles_path = roles
    inventory = inventories/hosts
    remote_user = {{user_with_access_GCP}}
    private_key_file = ~/.ssh/{{user_with_access_GCP}}
    
    [inventory]
    enable_plugins = host_list, script, yaml, ini, auto, gcp_compute
    ```

## Ansible provision to gcloud vm instance

1. Be inside the folder `ofn-install`.
1. Update `inventory/hosts` with the VM external IP. E.g `openfoodindia.org ansible_host=34.131.113.154`
1. Update the files `playbooks/deploy.yml`, `playbooks/provision.yml` and `playbooks/setup.yml` with appropriate values.

    ```yaml
    vars:
      gcp_project: ofn-india
      gcp_cred_kind: serviceaccount
      gcp_cred_file: ../ofn-india-access/ofn-india-475b34fb8604.json
      zone: "asia-south2-a"
      region: "asia-south2"
    ```
1. Pick a stable version to deploy from Open Food Network [releases](https://github.com/openfoodfoundation/openfoodnetwork/releases).
1. For the first time and only once, run the command
    ```bash
    ansible-playbook site.yml --limit=in-prod -e "git_version=v2.9.10" -vvvv
    ```
1. For future upgrades, run the command
    ```bash
    ansible-playbook playbooks/deploy.yml --limit in-prod -e "git_version=v2.9.10" -vvvv
    ```
1. To find the version installed on vm instance, login to vm instance with user `openfoodnetwork`
    ```bash
    ssh openfoodnetwork@{{vm_external_ip}}
    cd /home/openfoodnetwork/apps/openfoodnetwork/current
    git rev-parse --short HEAD
    ```
    Note the hash value returned above, then go [here](https://github.com/openfoodfoundation/openfoodnetwork/releases) and search for that hash. That will be the released version deployed.

## Overall changes made in ofn-install 
The changes made are already committed in repository. Make sure the public/private keys are present in your local ~/.ssh.
The following files needs to be available before deployment.
* ofn_india_ssh_keys
* ofn_india_cred_file.json
* files/keys/ofn-admin.pub
* files/keys/satyasarathy_gmail_com.pub
* inventory/host_vars/openfoodindia.org/secrets.yml
