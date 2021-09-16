# Set up the Graphical Budgeting Backend with Realm CLI

:warning: It is assumed that you have already created an Atlas account and a cluster before.

## 1. Install the Realm CLI

Install Realm CLI on your device.

<https://docs.mongodb.com/realm/cli/#std-label-realm-cli-quickstart>

:information_source: Use Realm CLI version 2.0 or higher.

## 2. Create a Realm App

Realm App can be created by MongoDB Atlas UI or Realm CLI. Choose the one you prefer.

MongoDB Atlas UI
<https://docs.mongodb.com/realm/get-started/create-realm-app/>

Realm CLI
<https://docs.mongodb.com/realm/deploy/create-with-cli/>

## 3. Create a programmatic API Key

To log into the Realm CLI, you need to create a programmatic API key.
In Atlas, select the Realm tab,  click Deploy in the left-hand navigation, select the Export App tab, and then click the Create Api Key button.

## 4. Export your Realm App Configuration

Realm App Configuration is provided by Graphical Budgeting, but realm_config.json should be replaced with the one of your environment. Export your Realm App Configuration to get that.

<https://docs.mongodb.com/realm/deploy/export-realm-app/>

## 5. Download Application Configuration For Graphical Budgeting

Of course, you can run the git clone command or use GitHub Desktop, we'll simply download it from GitHub to avoid confusion.
Access to the Graphical Budgeting Repository on the GitHub, select the Code tab and click the Code button. Then you can see Download Zip and click it.

<https://github.com/graphicalbudgeting/backend-config>

## 6. Extract the downloaded zip file and Override realm_config.json

Extract the downloaded zip file and place them under the directory set as Local Path when cloning your repository. Then, replace the realm_config.json in the root directory with your realm_config.json.

:information_source: The name of the root directory of the extracted file must match the directory name you set at Deployment in the left navigation menu of the Realm UI, Configuration tab, 2 Select your GitHub Repository, Directory.

:information_source: The name of the root directory of the file that Graphical Budgeting provide is [backend-config], so if you set a different name from this, be sure to change it to the name you set in the Deployment.

## 7. Deploy Realm App for Graphical Budgeting

### 7-1. Run the following command in your terminal to authenticate with the Realm CLI.

>realm-cli login --api-key [your public API key] --private-api-key [your private API key]

<https://docs.mongodb.com/realm/cli/realm-cli-login/>
  
### 7-2. Run the following command to deploy your Realm App for Graphical Budgeting.

>realm-cli push --local root directory of the Graphical Budgeting App Configuration --remote your Realm App ID or Name

<https://docs.mongodb.com/realm/cli/realm-cli-push/>

:information_source: If you navigate into the root directory of the Graphical Budgeting App Configuration, —local option can be omitted.

## 8. Verify that the Graphical Budgeting Backend is Properly Configured

Click Deployment in the left navigation menu of the Realm UI and select the History tab, then you can see the deployment history. Check the latest deployment status.