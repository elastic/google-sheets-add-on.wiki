This page is meant to guide you through configuring the Spreadsheet to Elasticsearch Sheets Add On.

### 1. Testing your connection
Before you can push data to your cluster, you need to verify that the add on can connect to it. To do this, you will need to provide the connection details in the form of host, port, and the authentication credentials if needed.

* **Host**: This is the address your cluster resides at, not including the schema (http(s)://) or the port (:9200). If you are using Found.no to host your cluster, this is the value listed under "Endpoints".

* **Port**: This is the number that comes after the host and is usually 9200 for http or 9243 for https. In Found.no, it is the number at the end of your endpoint, after the colon.

* **Use SSL**: Check this box if you usually connect to your cluster using https. Uncheck if using http.

* **Username/Password**: These are the username and password used to connect to your cluster. If you are using Found.no, these will be the username and password found in either your ACL file or Shield configuration. This user should have write access to the cluster. Please note, this is not the credentials used to login to your Found account.

Once you have entered this information, you should click the "Test connection" button. The Add on will attempt to connect to your cluster with the information you provided but will not request anything. As long as it gets a 200 OK response, everything should be good.

If there is an error, you will need to verify that you can connect to your cluster from an outside location first. Because of this, clusters running on your local machine will most likely not work, unless your machine is accessible from outside your network.

