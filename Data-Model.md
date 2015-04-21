## Data model
*tlob stand for text large object, and should be treated as a string or as a blob*



### UserProfile
see [django authentification service](https://docs.djangoproject.com/fr/1.8/topics/auth/) before creating this table...  

GA: generated automatically through django.contrib.auth
OTO:<table_name> : one to one relationship
MTM:<table_name> : many to many relationship

* *serial* **id** [PK] [GA]
* *string* **username** [GA]     
* *string* **first_name** [GA]
* *string* **last_name**     [GA]
* *string* **mail address**  [GA]
* *string* **password**     [GA]
* *date* **date_joined**     [GA]
* *date* **last_login**     [GA]
* *tlob* **registration_history**  

### ProfileContributer
 
* *serial* **id** [PK]
* *serial* **id_user** [OTO:UserProfile]  
* *string* **label** [INDEX]  
* *double* **latitude** [INDEX]  
* *double* **longitude** [INDEX]
* *base64* **img**  
* *string* **postal address**   
* *string* **description**   
* *tlob* **availability**  //Json  
* *string* **contact**  
* *boolean* **visible**  

### ProfileVisitor  

* *serial* **id** [PK]  
* *serial* **id_user**[OTO:UserProfile]  
* *string* **labels_interested_in** [INDEX]  
* *base64* **img**  
* *serial* **id_bid**
* *serial* **favorite**[MTM:ProfileContributer]  

### Tag

* *long* **id** [PK]  
* *string* **label** [INDEX]  
* *serial* **tagged** [MTM:ProfileContributer]  

### Bid

* *serial* **id_bid**
* *serial* **id_user**  //given to
* *serial* **id_profile** //issued for
* *String* **duration**       
* *Date* **expiration_date**