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