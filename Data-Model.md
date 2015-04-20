## Data model
*tlob stand for text large object, and should be treated as a string or as a blob*



### User_Profile
see [django authentification service](https://docs.djangoproject.com/fr/1.8/topics/auth/) before creating this table...

GA: generated automatically through django.contrib.auth

* *serial* **id** [PK] [GA]
* *string* **username** [GA]     
* *string* **first_name** [GA]
* *string* **last_name**     [GA]
* *string* **mail address**  [GA]
* *string* **password**     [GA]
* *date* **date_joined**     [GA]
* *date* **last_login**     [GA]
* *tlob* **registration_history**  
* *serial* **id_bid**

### Profile_contributer
 
* *serial* **id** [PK]
* *serial* **id_user** [OTO]  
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

* *serial* **id** [PK]
* *serial* **id_user**[OneToONE]
* *string* **labels_interested_in** [INDEX]  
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

### Tag-Profile association

* *long* **id_profile** [INDEX]  
* *long* **id_tag**   