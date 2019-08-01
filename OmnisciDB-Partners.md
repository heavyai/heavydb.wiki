Our Technology Partners collaborate with us to integrate their products with OmniSci. This includes Public Cloud Partners, OEM Hardware Partners and other 3rd parties.

# Where to find OmniSciDB in our Partner Marketplaces

* [Docker EE](https://hub.docker.com/_/omnisci-enterprise-edition)
* [Docker OSS](https://hub.docker.com/_/omnisci-open-source-edition)
* [GCP EE](https://console.cloud.google.com/marketplace/details/omnisci/omnisci-enterprise-edition-byol)
* [GCP OSS](https://console.cloud.google.com/marketplace/details/omnisci/omnisci-open-source-edition)
* [AWS EE](https://aws.amazon.com/marketplace/pp/B07Q38LD96/)
* [AWS OSS](https://aws.amazon.com/marketplace/pp/B07QHJV7X8/)
* [Azure EE](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/mapd.omnisci-platform/)


# Quickstart Guides

* [Docker](#docker)
* [Google Cloud Platform](#google-cloud-platform)
* [AWS](#aws)
* [Azure](#azure)

For a complete list of partners, [please visit the OmniSci website](https://www.omnisci.com/company/partners).

## Docker

### Quickstart for OmniSciDB and Docker

### CPU
The Docker CPU install requires the least preparation and configuration of the available installation choices.

* [Docker EE CPU Installation Recipe](https://www.omnisci.com/docs/latest/4_docker_cpu_ee_recipe.html)
* [Docker OS CPU Installation Recipe](https://www.omnisci.com/docs/latest/4_docker_cpu_os_recipe.html)

### GPU
Docker GPU installation requires additional preparation to enable the Docker container to take advantage of the NVIDIA cards on the host machine.

* [Docker EE GPU for Apt Installation Recipe](https://www.omnisci.com/docs/latest/4_docker_gpu_ee_apt_recipe.html)
* [Docker OS GPU for Apt Installation Recipe](https://www.omnisci.com/docs/latest/4_docker_gpu_os_apt_recipe.html)

Additional resources:
* [Docker and nvidia-docker Installation](https://github.com/omnisci/omniscidb/tree/master/docker)
* [Building OmniSci container](https://github.com/omnisci/omniscidb/tree/master/docker#building-omnisci-container)
* [Running OmniSci inside a container](https://github.com/omnisci/omniscidb/tree/master/docker#running-omnisci-inside-a-container)

* Complete and detailed instructions and additional links, please visit the [Getting Started with OmniSci and Docker](https://www.omnisci.com/docs/latest/4_docker.html) page. 

* Additional information, please view this helpful video on [Installing OmniSci Open Source for CPU with Docker](https://www.youtube.com/watch?v=09jp0XNzAHQ).

**Join the Discussion Group**

Join the conversation on the official online community with the [Docker discussion group and topic list](https://community.omnisci.com/topicpages/curatedtopics/csp-docker).
 
## Google Cloud Platform

In order to launch OmniSciDB on Google Cloud Platform (GCP), you must have an account. By going through the Quickstart below, you will be prompted to sign up if you do not already have an account.

### Quickstart for OmniSciDB and Google Cloud Platform 
* Launch OmniSci on Google Cloud Platform by selecting and configuring a GPU-enabled instance. Search for OmniSci on the omnisci-launcher-public project on Google Cloud Platform, and select a solution.
* On the solution Launcher Page, click Launch on Compute Engine to begin configuring your deployment.
* Complete the configuration on the new deployment page.
* Accept the GCP Marketplace Terms of Service and click Deploy.
* In the Deployment Manager, click the instance that you deployed.
* Launch the OmniSci Immerse client

**Boom!** On successful login, you see a list of sample dashboards loaded into your instance.

For the complete and detailed instructions and additional links, please visit the [Getting Started with OmniSci and Google Cloud Platform](https://www.omnisci.com/docs/latest/4_get_started_gcp.html) page or the [Launching OmniSci on GCP Tutorial](https://community.omnisci.com/viewdocument/launching-omnisci-enterprise-on-gcp/).

**Join the Discussion Group**

Join the conversation on the official online community with the [GCP discussion group and topic list](https://community.omnisci.com/topicpages/curatedtopics/csp-gcp).

## AWS
OmniSci AWS AMI (Amazon Web Services Amazon Machine Image) allows developers to try OmniSciDB and OmniSci Immerse in the cloud. Perform visual analytics with the included New York Taxi database (featured in [this video](https://www.youtube.com/watch?v=-2RmJODMhWI)), or import and explore your own data. 

### Quickstart for OmniSciDB and AWS

These are brief instructions that skip to specific tasks you must perform to deploy a sample environment.

* [Prerequisite](https://www.omnisci.com/docs/latest/4_get_started_aws_ami.html#prerequisite)
* [Launching Your Instance](https://www.omnisci.com/docs/latest/4_get_started_aws_ami.html#launching-your-instance)
* [Using OmniSci Immerse on Your AWS Instance](https://www.omnisci.com/docs/latest/4_get_started_aws_ami.html#using-omnisci-immerse-on-your-aws-instance)
* [Importing Your Own Data](https://www.omnisci.com/docs/latest/4_get_started_aws_ami.html#importing-your-own-data)
* [Accessing Your OmniSci Instance Using SSH](https://www.omnisci.com/docs/latest/4_get_started_aws_ami.html#accessing-your-omnisci-instance-using-ssh)

For the complete instructions and additional links, please visit the [Getting Started with OmniSci and AWS](https://www.omnisci.com/docs/latest/4_get_started_aws_ami.html) page or learn more with the [OmniSci-AWS Kinesis Tutorial](https://community.omnisci.com/viewdocument/omnisci-importing-data-from-kines).

**Join the Discussion Group**

Join the conversation on the official online community with the [AWS discussion group and topic list](https://community.omnisci.com/topicpages/curatedtopics/csp-aws).

## Azure

In order to get started with OmniSciDB on Azure, you must have a Microsoft Azure account. If you do not have an account, go to the [Microsoft Azure home page to sign up for one](https://azure.microsoft.com/en-us/).

### Quickstart for OmniSciDB and Azure

Get started by configuring your OmniSci instance.

* Log in to your Microsoft Azure portal.
* On the left side menu, create a Resource group, or use one that your organization has created.
* On the left side menu, click Virtual machines, and then click Add.
* Create your virtual machine.
* Click Review + create. Azure reviews your entries, creates the required services, deploys them, and starts the VM.
* Once the VM is running, select the VM you just created and click the Networking tab.
* Click the Add inbound button and configure security rules to allow any source, any destination, and destination port 9092 so you can access OmniSci Immerse from a browser on that port.Consider renaming the rule to 9092-Immerse or something similar so that the default name makes sense.
* Click Add and verify that your new rule appears.

The Azure-specific configuration is complete. 

Next, follow [standard OmniSci installation instructions](https://www.omnisci.com/docs/latest/4_installation_recipes.html) for your Linux distribution and installation method.

For the complete instructions with screenshots, please visit the [Getting Started with OmniSci and Azure](https://www.omnisci.com/docs/latest/4_get_started_azure.html) page or check out the [OmniSci-Azure Power BI Tutorial](https://community.omnisci.com/viewdocument/using-omnisci-as-data-source-for-po).

**Join the Discussion Group**

Join the conversation on the official online community with the [Azure discussion group and topic list](https://community.omnisci.com/topicpages/curatedtopics/csp-azure).

# Become a Partner
Interested in becoming an OmniSci Partner? Learn more about [partnerships](https://www.omnisci.com/company/partners) and apply to become a partner.