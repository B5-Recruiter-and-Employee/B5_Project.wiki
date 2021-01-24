# Our dummy data for MongoDB and Elasticsearch
(This example uses the collection "jobs" as an example, but everything applies for candidates too!)

1. Open three separate terminal tabs. Run  our app, Elasticsearch, and Kibana respectively in them. You run Elasticsearch and Kibana like this after navigating into their folders:
```
bin/elasticsearch.bat
bin/kibana.bat
```
2. Open MongoDB compass, connect with the current database ```mongodb://localhost:27017/rem_matching_test``` and open the jobs collection. 

3. Elasticsearch runs on ```localhost:9200```. Use this query to see the jobs in Elasticsearch: ```http://localhost:9200/jobs/_search```

4. Seed data or delete everything by using the `seed.js` and `clear_db.js` files. Open a fourth terminal tab and use these commands after navigating into the project folder:
```
node clear_db.js
node seed.js
```
5. Add a couple new jobs. Now you can go to Kibana (runs at ```http://localhost:5601```) and create a new index pattern for our jobs collection.

6. In case you had seeded the data to MongoDB and ES before, but need to seed it another time to update the dummy data in the database, the collections should be dropped in MongoDB either with commands or in MongoDB Compass by clicking on the collection name and selecting "Drop Collection" from the drop-down menu. Do not forget to delete the data from Elastic Search as well by runnung in the Console - Development tools - Kibana the delete command:

```DELETE job_offers```

Without deleting the previously seeded data in ES, user can have duplicates of data or errors.

### Additional tip: 
if you get an unique key error while trying to insert new candidates:
go to candidates collection on MongoCompass -> Indexes -> Drop the email index

### In Kibana
Query the jobs in your database on Kibana. 
Navigate: Management -> Dev tools
and query this:
```GET jobs/_search```

The jobs are saved in MongoDB first and after that into Elasticsearch using the mongoosastic module. If you use queries to edit the data in Kibana, the changes won’t be saved into MongoDB. 