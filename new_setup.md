### Introduction

The introductory starter kit outlines how to programmatically access Watson Data Platform data assets, such as connections to data services (represented in the scenario by Cloudant and Db2 Warehouse) and data files. 

 [[img/overview.png]]

Complete the following steps to set up your Cloud environment for the starter kit.

 * Log in to [Data Science Experience](http://datascience.ibm.com/analytics) (or sign up).

### Provision data catalog and data services
* Provision a Data Catalog service
  * [Open the Bluemix catalog in a new browser window and provision a Data Catalog](https://console.stage1.bluemix.net/catalog/services/data-catalog) (it's free!)
  * Close the browser window.
  * Switch back to [Data Science Experience](http://datascience.ibm.com/analytics).

* Provision a Cloudant NoSQL DB service instance. If you already have an instance in Bluemix skip this step.
  * Click **Data Services** > **Services**.

    [[img/data_services_services_menu.png]]
  * Click  **Create new**, select **Cloudant NoSQL DB** and choose the **Lite** plan, which is free.
  * Confirm your selection. The service is provisioned.
  * Create an empty database
    * Click on **...** to open the action menu and select **Manage on Bluemix** from the drop-down menu. 
      
      [[img/manage_on_bluemix.png]] 
    * The Cloudant service page opens in a new browser window. Click **Launch**.

      [[img/launch_cloudant_console.png]] 
    * Select the _Databases_ tab on the left hand side.
    * Click **Create Database** and enter a database name.

      [[img/create_cloudant_database.png]] 
    * Close the browser window.

* Provision a Db2 Warehouse service instance. If you already have an instance in Bluemix skip this step.
  * Click **Data Services** > **Services**.
  * Click **Create new**, select **Db2 Warehouse on Cloud** and choose the **Entry** plan, which is free for data storage less than 1GB.
  * Confirm your selection. The service is provisioned.

    [[img/services_provisioned.png]]

Next, create a project and add data assets.

***

### Create a project and add data assets

A project organizes resources, such as data assets and notebooks.

#### Create a project
  * Select **Projects** > **View All Projects**.
  * Click **New project**.
  * Enter project name **data access demo** and choose **Cloud Object Storage (Beta)** as _Storage type_.

  [[img/create_project.png]]
  * Click **Create**.

#### Add database connections to the project

A connection provides access to data that's stored in the cloud or on-premise.

  * On the project page select the **Assets** tab.
      
    [[img/add_to_project.png]]
  * Create a Cloudant connection
    * Select **Add to project** and select **Connection** from the drop-down.
    * Choose Cloudant from the list of existing services.

      [[img/new_connection_wizard.png]]
    * Click **Create**. The new connection is displayed under _Data assets_.

    [[img/connection_1_created.png]]
   
  * Create a Db2 Warehouse connection
    * Select **Add to project** and select **Connection** from the drop-down.
    * Choose Db2 Warehouse from the list of existing services.
    * Click **Create**. The new connection is displayed under _Data assets_.

   [[img/connections_created.png]]
  
#### Add a data file to the project

Data files can be shared by adding them to a project.

  * Upload a data file
   * Download [this csv file](https://raw.githubusercontent.com/ibm-watson-data-lab/wdp-skit-cookbook/master/SETUP/sample_csv_file.csv) to your local machine (or use any other csv file you might already have).
   * Select **Add to project** and select **Data asset** from the drop-down.   
   * In the **Files** tab browse to the downloaded file and add it to your project.

   [[img/file_uploaded.png]]

The data file is now stored in Cloud Object Storage and can be loaded into notebooks or applications.

Your project should now contain three data assets: 
 * a csv file, 
 * a connection to a Cloudant NoSQL database, and 
 * a connection to a Db2 Warehouse on Cloud database.

  [[img/asset_setup_complete.png]]
