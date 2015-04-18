## Technical specifications

### Versions

Django : [1.8](https://docs.djangoproject.com/en/1.8/releases/1.8/)  
Python : [3.4.3](https://www.python.org/downloads/release/python-343/)  
AngularJS : [1.3.15](https://code.angularjs.org/1.3.15/docs/api)

### URLs

#### Template URLS

* **Home page** (authentified or not) *[domain]/*   
* **User page** (consultation and modification) *[domain]/user/[id_user]/*
* **Profile page** (consultation and modification) *[domain]/profile/[id_profile]/*

#### RESTful API urls

**Main URL :**  *api.[domain]/rest/*

**User related :**  
* **base URL** *api.[domain]/rest/user/*
* **stared profile** *api.[domain]/rest/user/[id_user]/star/[id_profile]*

**Profile related :**
* **base URL** *api.[domain]/rest/profile/*

**Search related :**
* **base URL** *api.[domain]/rest/search/*

### Front end

#### AngularJs

Do not hard-code URLs in javascript, [read this](http://django-angular.readthedocs.org/en/latest/reverse-urls.html#reverse-urls) for more informations.