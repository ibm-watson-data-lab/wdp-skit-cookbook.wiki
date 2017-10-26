## Setup

The starter kit illustrates how to access data from data services connections and data files that reside in a DSX project.

* Log in to [Data Science Experience](http://datascience.ibm.com/analytics) (or sign up).
* Provison a Cloudant NoSQL DB service instance if you you don't have one yet.
  * Click **Data Services** > **Services**.
  * Click  **Create new**, select **Cloudant NoSQL DB** and choose the **Lite** plan, which is free.
  * Confirm your selection. The service is provisioned.
  * TODO create a database TODO
* Provison a Db2 Warehouse service instance if you you don't have one yet.
  * Click **Data Services** > **Services**.
  * Click **Create new**, select **Db2 Warehouse on Cloud** and choose the **Entry** plan, which is free for data storage less than 1GB.
  * Confirm your selection. The service is provisioned.

First create a project. 
> In this project you will define connections to the two data services you've provisioned and upload a text data file. The code examples will illustrate how to use the Watson Data Platform APIs to access those services and how to download data files.

* Create a project.
  * Select **Projects** > **View All Projects**.
  * Click **New project**.
  * Enter project name **data access demo** and choose **Cloud Object Storage (Beta)** as _Storage type_.
  * Click **Create**.

Next add connections to the Cloudant database and the DB2 Warehouse database.
  * Select the **Assets** tab.
  * Create a Cloudant connection
    * Click **New data asset** and select the **Connections** tab.
    * Click **Create connection**.
    * Enter a connection name, such as **my nosql database**.
    * Pick **Data Service** as _Service category_ and select the **Cloudant NoSQL DB** as the _Service instance_.
    * Click **Create**. The new connection is displayed in the _Data assets_ category.
   
  * Create a Db2 Warehouse connection
    * Click **New data asset** and select the **Connections** tab.
    * Click **Create connection**.
    * Enter a connection name, such as **my warehouse database**.
    * Pick **Data Service** as _Service category_, select **Db2 Warehouse on Cloud** as the _Service instance_ and **BLUDB** as _Database_.
    * Click **Create**. The new connection is displayed in the _Data assets_ category.
  
Next, add a data file to the project.

  * Upload a data file
   * Download [this csv file](https://raw.githubusercontent.com/ibm-watson-data-lab/wdp-skit-cookbook/master/SETUP/sample_csv_file.csv) to your local machine (or use any other csv file you might already have).
   * Click **New data asset** and select the **Files** tab.
   * Browse to the downloaded file and add it to your project.

Your project should now contain three data assets: a csv file, a connection to a Cloudant NoSQL database and a connection to a Db2 Warehouse on Cloud database.

