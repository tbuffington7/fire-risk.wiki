# Calculating scores from synthetic data
The purpose of this Wiki is to familiarize users with the process of generating performance scores locally as well as how to calculate scores based on custom queries. For example, a user may want to calculate a performance score for a specific department for only a specific year. Furthermore, this guide should ensure that users incorporate all required elements for the score calculations so that locally generated scores match those displayed on the FireCARES website. 

Prior to using this guide, please make sure that you have successfully installed according to the instructions described at https://github.com/FireCARES/fire-risk. You must have PostgresSQL installed (available here: https://www.postgresql.org/download) Also, make sure your IP address is whitelisted for queries to the NFIRS database (contact Joe Meilinger for access). You should also receive a username and password for accessing the database.
Once installed, the DIST model can be found in the directory /fire-risk/fire_risk/models/DIST/DIST.py

It accepts arguments of fire spread counts. The idea is that higher performing departments are able to keep more fire contained to lower spread classifications. Let’s go ahead and calculate our first performance score. To do this, navigate to the folder that contains DIST.py and create a script with the following lines:

```python
from fire_risk.models import DIST

dist = DIST(floor_of_origin=34, beyond=12, object_of_origin=170, room_of_origin=190, building_of_origin=74, floor_extent=False)
dist.gibbs_sample()
```
This will import the DIST model to your current script. Then it creates a DIST object called “dist” that holds the fire spread counts of the hypothetical department to be evaluated. It is worth noting that object of origin fires and room of origin fires combined into one bin, and setting floor_extent to false makes it so that the floor of origin and building of origin counts are combined into the same bin. The last line executes the gibbs_sample method, which returns the actual performance score. Keep in mind that the proportion of each spread category is what determines the scores, not the total number of fires.  

# Calculating scores NFIRS data
Running the DIST model with hard coded values is useful for testing the code or making plots, but generally, it is more useful to query actual department data from NFIRS. Before doing this, it is recommended that you ensure you are able to connect to the NFIRS database through the terminal by running the following command:
'psql -h firecares-restore.c3gxdjk57saa.us-east-1.rds.amazonaws.com -U [user_name] -d nfirs'
You will then be prompted to enter your password. If everything is configured properly, you will have access to the NFIRS database through the terminal. 

Next, you will need to edit .pg_service.conf using your favorite text editor. If it does not exist,  go ahead and create the file. Add the following to .pg_service.conf:

```
[nfirs]
host=firecares-restore.c3gxdjk57saa.us-east-1.rds.amazonaws.com
port=5432
user=[user_name]
dbname=nfirs
password=[password]
```

