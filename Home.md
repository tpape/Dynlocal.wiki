# Dynlocal wiki

## Specifications

### Use cases

#### UC_0 - Accessibility

The application should determine if the client device is a mobile or desktop client and redirect the mobile client to the mobile version of the application.  
The application must implement internationnalisation since the begining (with [Django](https://docs.djangoproject.com/fr/1.8/topics/i18n/) by delivering JSON file that contains key-values that will be used by Angular and/or directly with [AngularJs](https://docs.angularjs.org/guide/i18n)).

#### UC_1 - User location

The user sets his position on a map with a clic or by typing his address on the magic-bar (see [UC_3](https://github.com/tpape/Dynlocal/wiki#uc_3---magic-bar)).

> **Technical notes** :  
>We will use OpenStreetMap as map provider, and a JavaScript library for the frontend integration (For example, [Leaflet](http://leafletjs.com/)). 

#### UC_2 - Map based search

The user defines a radius in km or duration (better) to limit the search perimeter. Profiles that are located on this perimeter is displayed as pins on the same map.

> **Technical notes** :  
> The calculation of the perimeter should be based on real road circuit. The distance can be estimated by using a home-hosted service ([OSRM backend](https://github.com/Project-OSRM/osrm-backend/wiki/Server-api)) or with a external commercial service ([graphhopper API](https://github.com/graphhopper/directions-api/blob/master/docs-matrix.md)).   
>We can pre-estimate wich profil is in the perimeter by drawing a virtual zone and checking the distance criteria afterward to give a precise information to the user.

#### UC_3 - Magic bar

A search bar that provides lots of services, as setting user location, selecting a specific profile, searching for profiles with key-words, adding somme tags to limit the search results...   

#### UC_4 - User authentification

To limit the number of users (the point is we don't want to affraid profile owners with billions of visitors, they usualy are small structurs and that is a survival key point), a regristration is requiered to access to the data. A unauthentified user only has access to the UC_1 and UC_2. But not to any profile detail other than the pin on the map. A registration is charged for. Some invitations will be given to the profile owners.   
By now, the term user will exclusivly refer to a registered user.

#### UC_5 - Search results 

The user can clic on a pin mentionned on the [UC_2](https://github.com/tpape/Dynlocal/wiki#uc_2---map-based-search)) to display a little tooltip that contains a quick  description of the profile (Name, activity, exact distance, phone number, ...) and a link to the full description (google map style).  
We can think about adding the result list under the map. 

#### UC_6 - Search criteria

The user is able to filter his search results with : 
- Location and radius
- Key words
- Pre-defined Tags

#### UC_7 - Profile creation/administration

A profile owner can create a profile with a simple form. A special page is dedicated to the profile owner registration and profile creation. This administration page has to be professionnal but simple, the target audience is not expected to have high internet browsing skills.  
The requiered fields are : 
- A profile name
- A location : 
	- postal address
	- latitude/longitude (map pointing)
- A description of the activity 
- Some tags 
- Availability informations (season, schedule, ...)
- Contact (phone number, mail address)

The owner can choose if his profile is visible or not on the user view. He can't make it visible if all the requiered fields are not  filled.  
After each modification on the profile, a validation is by a administrator/moderator is requiered before publishing. 

## Data model
*tlob stand for text large object, and should be treated as a string or as a blob*



### User
see [django authentification service](https://docs.djangoproject.com/fr/1.8/topics/auth/) before creating this table...

GA: generated automatically through django.contrib.auth

* *serial* **id** [PK] [GA]
* *string* **username** [GA]   
              ^-----[requiered ? Can't we get rid off username and base auth on email ?]  
* *string* **first_name** [GA]
* *string* **last_name**     [GA]
* *string* **mail address**  [GA]
* *string* **password**     [GA]
* *date* **date_joined**     [GA]
* *date* **last_login**     [GA]
* *tlob* **registration_history**  
              ^-----[May-be we should use a mongodb to store this kind of data]  
* *serial* **id_bid**

### Profile_contributer
 
* *serial* **id** [PK]
* *serial* **id_user** [FK]  
                         ^----[One user = One profile ? And one profile = one account ?]  
* *string* **label** [INDEX]  
* *double* **latitude** [INDEX]  
* *double* **longitude** [INDEX]
* *string* **img_path**  
               ^----[base64]  
* *string* **postal address**   
* *string* **description**   
* *tlob* **availability**  
            ^----[JSON]    
* *string* **contact**  
* *boolean* **visible**  

### Profile_visitor  

      ^---[Can't we include these fields on the User model ?]  

* *serial* **id** [PK]
* *serial* **id_user**[FK]
* *string* **labels_interested_in** [INDEX]
               ^----[What for ?]
* *string* **img_path**  
              ^---[base64]  

### Tag

* *long* **id** [PK]  
* *string* **label** [INDEX]  

### Bid
* *serial* **id_bid**
* *serial* **id_user**  //given to
* *serial* **id_profile** //issued for
* *Date* **value**       
* *Date* **expiration**

### Stared-Profile association

* *long* **id_user**   
* *long* **id_profile**   

### Account-Profile association

* *long* **id_profile**  
* *long* **id_user**

### Tag-Profile association

* *long* **id_profile** [INDEX]  
* *long* **id_tag**   