After cloning this project, you may need to adapt your workspace to work with a multi-environment configured files.
In fact, this project is configured to work perfectly in a heroku environment and in local.

### Step 1. Virtualenv installation

install virtualenv  
`$ pip install virtualenv`

Generate your virtual environment in your workspace  
`$ virtualenv --no-site-packages <venv_directory_name>`  
> The venv directory could be created on [repository]/tmp/ and will not be tracked by Git. 

### Step 2. activating virtualenv

Go to the generated virtualenv files  

**For Windows:**  
Use the classic terminal (no powershell)   
`$ cd <directory_name>/Scripts `  
**For LINUX/MAC**  
`$ cd <directory_name>/bin`  

then:  

`$ activate`

the prompt will change and all the changes done from now on will be applied to you virtual environment;  

### Step 3. Setup the dependencies

go back to your workspace root directory and install all the dependencies packages in requirements.txt  
`(<directory_name>)$ pip install -r requirements.txt`

Make sure all of the files are installed:  

`$ pip freeze`  

the list in requirements.txt has to match with the original file. (no changes)  

### Step 4. Generate a django secret key

[Django Secret Key Generator](http://www.miniwebtool.com/django-secret-key-generator/)

### Step 5. Configure virtual environment variables

**For Windows:**  
edit activate.bat with your favorite text editor. Before the `:END` line add the following :  

`set "SECRET_KEY=<Generated_Djanog_Secret_KEY>"`  
`set "DATABASE_URL=<postgres://username:password@localhost:port/database_name>"`

**For MAC/Linux:**  
Add the following lines at the end of bin/activate script of the virtualenv  

`export SECRET_KEY=<Generated_Djanog_Secret_KEY>`  
`export DATABASE_URL=<postgres://username:password@localhost:port/database_name>`

### Step. 6 Quit Virtual environment  

`$ deactivate`

In order for these variable to be taken into account by your server. Launch your server within the virtual environment activation