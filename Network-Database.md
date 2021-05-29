# Network Database

As previously said in [this page](https://github.com/EpitechIT2020/B-YEP-500-PAR-5-1-area-thomas.pean/wiki/Global-Description), our database is not hosted locally.

Our database is a mongodb database, hosted on Atlas.

Only the server interact with our database, the clients will not call them.

Since we did this choice we need an interface to get information from our database, that's why we have these 2 objects that will do all the interactions with our database.

<p align="center">
    <img src="https://github.com/EpitechIT2020/B-YEP-500-PAR-5-1-area-thomas.pean/blob/master/images/uml_network.png">
</p>

The "Network Data base" is here to identify, register, and give a JWT to users.

The "Action Getter" is here to get all the information related to the AREA (action/reaction) information to the AREA Core.
