Updated on: 04.08.2023
meshStack Version: 2023.7.0

Here you can find a full example of how to create a building block block based on a Terraform module in this repository.

## Creating the Building Block Definition

1. In meshStack's **ADMIN AREA**, from the left sidebar scroll down until you find the **Building Block** section. Click on **"Create new Definition"**
<img width="1728" alt="image" src="https://github.com/meshcloud/building-blocks/assets/96071919/ac07affe-16d9-4130-abad-6dbeef073fbc">

2. Enter the **Definition Name**, **Description** and **Logo** of your building block. Click on Next.
<img width="1713" alt="image" src="https://github.com/meshcloud/building-blocks/assets/96071919/98b0b07b-8c42-4fef-ac19-895ecef9f24c">

3. Choose your **Supported Platforms** (You may choose more than one option based on your Terraform code) and select **Terraform** as **Implementation Type**.
  - Enter you **Terraform Version**
  - Enter the root path of building block repository in **Git Repository URL** (https://github.com/meshcloud/building-blocks.git)
  - Add the rest of the path to **Git Repository Path** (azure/terraform/logic-apps/logic-app-standard)
<img width="1715" alt="image" src="https://github.com/meshcloud/building-blocks/assets/96071919/14a31430-a30e-429c-a084-e25f3a3a4ada">

Note: If you want to use a private repository, add the SSH URL instead of HTTPS, and then upload your **Private SSH Key**

4. In the next page, you can add dependency between building blocks. For example a "Virtual Machine" building block which have a dependency with a "Virtual Network" building block.
<img width="1727" alt="image" src="https://github.com/meshcloud/building-blocks/assets/96071919/b411ed67-1bd8-4059-a720-a2e5e2d840f4">

5. In the **Inputs** page, add the variables in your terraform module as desired:
  - for your **Backend** file, enter "Backend.tf" as the name of the input, choose "File" in the type, and "Static" as source. Then upload your backend.tf file
<img width="1718" alt="image" src="https://github.com/meshcloud/building-blocks/assets/96071919/0aa5c88f-733e-4829-9a02-219dd104928c">

  - You have to also enter the details of the **Service Principal** which will deploy this building block in your environment. (e.g. for Azure Service Principal, Add **ARM_CLIENT_ID** and **ARM_CLIENT_SECRET** as Environment Variable and make sure to turn on the **Encryption** switch)
<img width="1718" alt="image" src="https://github.com/meshcloud/building-blocks/assets/96071919/a3534b47-a3c5-4453-91d7-854f18c42348">

6. In the next page, Add your terraform outputs which will be later in the output box of your building block. Then Click on **Create Building Block**.
Congratulations!! You have made your building block definition. Now you or your internal customers can add it to their tenants inside their project to get actually deployed in their environment.

to do so, do as follows:

## Add building block to a Tenant

1. From the top bar, Navigate to your **Workspace**. Then inside your **Project** find the **Tenant** that you want to add the building block into and click on "**View more details**".

<img width="1726" alt="image" src="https://github.com/meshcloud/building-blocks/assets/96071919/957e5e76-940b-4610-bd34-9e17fc040445">

<img width="1717" alt="image" src="https://github.com/meshcloud/building-blocks/assets/96071919/abaa5f6c-92ce-47a7-9c8e-95bfd4c1bd7a">

<img width="1721" alt="image" src="https://github.com/meshcloud/building-blocks/assets/96071919/73057dd2-6347-44bb-87ae-5458b0f6a13f">


2. Click on **Building Blocks** tab, Then "**Add Building Block**"

<img width="1725" alt="image" src="https://github.com/meshcloud/building-blocks/assets/96071919/7b009c05-d134-4f89-9021-1d19bee9e46b">

<img width="1724" alt="image" src="https://github.com/meshcloud/building-blocks/assets/96071919/43688267-413c-43f5-9cd5-f1bae6daa387">

3. Click on the building block you have created, Enter a name for it. Click on **Done** and then **Save**.
<img width="1716" alt="image" src="https://github.com/meshcloud/building-blocks/assets/96071919/1b805ddc-e34e-4923-8beb-28dee3e162a3">

4. Then in **Building Blocks** tab you can see that your building block is being deployed (Creation Pending)
<img width="1214" alt="image" src="https://github.com/meshcloud/building-blocks/assets/96071919/077b9478-1c9d-4244-b51e-ca78f82b7757">

5. You can click on **View more details** to get more information like inputs and outputs of that Building Blocks.
<img width="1711" alt="image" src="https://github.com/meshcloud/building-blocks/assets/96071919/1063e552-ebba-4870-b5fb-f23fe301aac6">

6. If you want to view the **Terraform Logs** during the deployment, please navigate to the "Admin Area", and select "Tenants" from the left side bar. 
<img width="1728" alt="image" src="https://github.com/meshcloud/building-blocks/assets/96071919/cc36929b-72f4-4203-8752-a372837a6cf7">

Find the Tenant that you have deployed the Building block into and Click on "View more"
<img width="1712" alt="image" src="https://github.com/meshcloud/building-blocks/assets/96071919/78d72a23-16ec-42cd-918d-d1b6908e8c63">

Then in the **Building Blocks** tab click on one the building blocks.
<img width="1713" alt="image" src="https://github.com/meshcloud/building-blocks/assets/96071919/3625eb07-8620-4968-828f-b2dd30a6ebe9">
 