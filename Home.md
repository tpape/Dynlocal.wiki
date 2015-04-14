# Dynlocal wiki

## Specifications

### Use cases

#### UC_1 - User location

The user sets his position on a map with a clic or a typing his address on the magic-bar (see [UC_3](https://github.com/tpape/Dynlocal/wiki#uc_3---magic-bar)).

> **Technical notes** :  
>We will use OpenStreetMap as map provider, and a JavaScript library for the frontend integration (For example, [Leaflet](http://leafletjs.com/)). 

#### UC_2 - Map based search

The user defines a radius in km or duration to limit the search perimeter. Profiles that are located on this perimeter will be displayed as pin on the same map.

> **Technical notes** :  
> The calculation of the perimeter should be based on real road circuit. The distance can be estimated by using a home-hosted service ([OSRM backend](https://github.com/Project-OSRM/osrm-backend/wiki/Server-api)) or with a external commercial service ([graphhopper API](https://github.com/graphhopper/directions-api/blob/master/docs-matrix.md)).   
>We can pre-estimate wich profil is in the perimeter by drawing a virtual zone and checking the distance criteria afterward to give a precise information to the user.

#### UC_3 - Magic bar

A search bar that provides lots of services, as setting user location, selecting a specific profile, searching for profiles with key-words, adding somme tags to limit the search results...

#### UC_4 - User authentification

To limit the number of users (the point is we don't want to affraid profile owners with billions of visitors, they usualy are small structurs and that is a survival state), a regristration will be requiered to access to the data. A unauthentified user will only have access to the UC_1 and UC_2. But not to any profile detail other than the pin on the map. A registration will be charged for. Some invitations will be given to the profile owners.   
By now, the term user will exclusivly refer to a registered user.

#### UC_5 - Search results 

The user can clic on a pin mentionned on the [UC_2](https://github.com/tpape/Dynlocal/wiki#uc_2---map-based-search)) to display a little tooltip that contains a quick  description of the profile (Name, activity, exact distance, phone number, ...) and a link to the full description (google map style).  
We can think about adding the result list under the map. 

#### UC_6 - Search criteria

The user will be able to filter his search results with : 
- Location and radius
- Key words
- Pre-defined Tags