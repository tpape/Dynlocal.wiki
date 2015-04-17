## Data model
*tlob stand for text large object, and should be treated as a string or as a blob*

### Profile
 
*long* **id** [PK]  
*string* **label** [INDEX]  
*double* **latitude** [INDEX]  
*double* **longitude** [INDEX]  
*date* **creation**  
*date* **expiration**  
*tlob* **registration_history**  
*string* **postal address**   
*string* **description**   
*tlob* **availability**  
*string* **contact**  
*boolean* **visible**  

### Account
see [django authentification service](https://docs.djangoproject.com/fr/1.8/topics/auth/) before creating this table...

*long* **id** [PK]  
*string* **mail address**  
*date* **creation**  
*date* **expiration**  
*tlob* **registration_history**  
*long* **id_bid**   
*string* **name**  
*string* **last_name**  
*double* **latitude**  
*double* **longitude**  
*tlob* **stared**

### Tag

*long* **id** [PK]  
*string* **label** [INDEX]  

### Verification

*long* **id_profile**  

### Bid

*long* **id_bid**  
*long* **id_profile**  
*long* **id_account**    
*date* **expiration**

### Account-Profile association

*long* **id_profile**  
*long* **id_account**

### Tag-Profile association

*long* **id_profile** [INDEX]  
*long* **id_tag**   


