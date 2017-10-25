## Setup

* Log in to [Data Science Experience](http://datascience.ibm.com/analytics) (or sign up).

This demo utilizes two data services: Cloudant NoSQL DB and Db2 Warehouse.

* Provison a Cloudant NoSQL DB service instance.
  * Click **Data Services** > **Services**.
  * Click  **Create new**, select **Cloudant NoSQL DB** and choose the **Lite** plan, which is free.
  * Confirm your selection. The service is provisioned.
* Provison a Db2 Warehouse service instance.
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

Next add a connection to the Cloudant database and the DB2 Warehouse database.
  * Select the **Assets** tab.
* 
