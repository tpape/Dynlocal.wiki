## Technical specifications

### Versions
**Backend:**  
Django : [1.8](https://docs.djangoproject.com/en/1.8/releases/1.8/)  
Python : [3.4.3](https://www.python.org/downloads/release/python-343/)  
**Fronend:**  
AngularJS : [1.3.15](https://code.angularjs.org/1.3.15/docs/api)  
Bootstrap: [3.3.4](https://http://getbootstrap.com/getting-started/)  
### URLs

#### Template URLS

* **Home page** (authentified or not) *[domain]/*   
* **User page** (consultation and modification) *[domain]/user/[id_user]/*
* **Profile page** (consultation and modification) *[domain]/profile/[id_profile]/*

#### RESTful API urls

**Main URL :**  *[domain]/rest/*

**User related :**  
* **base URL** *[domain]/rest/user/*
* **stared profile** *[domain]/rest/user/[id_user]/star/[id_profile]*

**Profile related :**
* **base URL** *[domain]/rest/profile/*

**Search related :**
* **base URL** *[domain]/rest/search/*

### Front end

#### AngularJs

Do not hard-code URLs in javascript, [read this](http://django-angular.readthedocs.org/en/latest/reverse-urls.html#reverse-urls) for more informations.