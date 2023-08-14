# How to Setup the backend for the building block's terraform state file
*This page is concerning building blocks, which are based on terraform configuration language*

Before embark on your journey with the building blocks, unlocking a vast realm of possibilities and unveiling the wonders it holds for you, you need to setup a storage to hold your terraform state file.

Based on your provider you can leverage one of the following terraform modules to create your storage account.

## Requirements

1. A cloud shell in Azure/GCP or web shell in AWS, Or local machine with Terraform installed. 
    - You can use [this link](https://developer.hashicorp.com/terraform/tutorials/aws-get-started/install-cli) to install terraform based on your OS.

2. Install your cloud provider's CLI with one of the following link:
    - Azure: [How to install the Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli)
    - AWS: [Install or update the latest version of the AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)
    - GCP: [Install the gcloud CLI](https://cloud.google.com/sdk/docs/install)

3. Create a **main.tf** file and copy over one of the following terraform codes:
    - Azure:
    **main.tf**
    ```

    ```

    - AWS:
    **main.tf**
    ```

    ```

    - GCP:
    **main.tf**
    ```

    ```

4. login to your environment from the CLI (e.g. for azure ```az login```)
5. run ```terraform init```, ```terraform plan``` and ```terraform apply``` to deploy the storage account
6. save the ouputs and insert them respectively in the **backend.tf** file as it discussed in [this wiki page]()