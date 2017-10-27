### Introduction

The introductory starter kit outlines how to programmatically access Watson Data Platform data assets, such as connections to data services (represented in the scenario by IBM Cloudant NoSQL DB and IBM Db2 Warehouse on Cloud) and data files. 

 [[img/overview.png]]

Complete the following steps to set up the environment.

 * Log in to [Data Science Experience](http://datascience.ibm.com/analytics) (or sign up).

### Add a data catalog and data services
1. Add a Data Catalog
   1. Click on the avatar icon on the upper right hand side (it displays your initials by default.)
   1. From the menu select **Add Other Apps** and add a Data
1. Provision a Cloudant service instance. If you already have an instance in IBM Cloud skip this step.
   1. Open the services page by choosing **Services** from **Data Services** menu.
   1. Provision a free **Cloudant NoSQL DB** service instance using the **Lite** plan.
   1. Create an empty database in this instance.
     1. Open the Cloudant service page by choosing the **Manage on Bluemix** action. 
     1. Launch the Cloudant web console.
     1. In the new browser window select the _Databases_ tab on the left hand side and create a database using any name.
     1. Close the Cloudant web console browser window.
1. Provision a Db2 Warehouse on Cloud service instance. If you already have an instance in IBM Cloud skip this step.
  1. Open the services page by choosing **Services** from **Data Services** menu.
  1. Provision a free **Db2 Warehouse on Cloud** service instance using the **Entry** plan. (This service is free for data storage less than 1GB.)

Next, create a project and add data assets.

***

### Create a project and add data assets

A project organizes resources, such as data assets and notebooks.

#### Create a project
  1. Open the projects view by choosing **View All Projects** from the **Projects** menu.
  1. Create a new project named **data access demo** and choose **Cloud Object Storage (Beta)** as _Storage type_.

#### Add database connections to the project

A connection provides access to data that's stored in the cloud or on-premise.

  1. On the _data access demo_ project page select the **Assets** tab.
  1. Create a Cloudant connection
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
