Welcome to the django wiki!

## Start the project 
```
django.admin startproject Hello
```

open the Hello folder and run the server
```
python manage.py runserver
```

### basic website requirement
HTML, CSS, Javascript. django just provides us help with database and other tools for website.

HTML: It is a markup language that provides a Static skeleton to web application and websites.

CSS: It is a style sheet language that is used to handle the presentation of the webpage containing HTML

JS: is the brain of html and css. Dynamic web applications and websites.

DJANGO: Framework for web applications in python. Offers a big colection of modues that you can use in your projects. Save developers time. 
* Database connector available
* Own url dispatcher. 

## Benefits of using django Web framework

## MVT Architecture (Software design pattern)
Model:
* Information for creating database.
* Python class 

View:
* Pulls data from model database and sends to template by creating python variables
* Creates a view for the database and sends the data to templates

Template:
* html, css and javascript but contains some placeholders

## Crete app
```
python manage.py startapp
```
create urls.py in app

## Project functionality flow
* Start the server
* Add a path to the server path for example ''(nothing) or '/admin'.
* When you load this path the website flow goes directly to the project's urls.py file. This is the Hello/urls.py file
* Now in the file we look for path specified. 
* In the main urls.py file add a path to the app>urls.py file. 

### From app>urls.py call views based on path
* Call views by calling views functions. 
* In app>views.py create function definitions for the webpages.

### Create templates and static folders in the Project main folder
* Static: Anything static visible to the user. Images, files etc.
* Add **STATICFILE_DIR=[]** from documentation in settings.py
* Now you can search for files using /static/test.txt where the path of test.txt is static>test.txt

### Templates
* Create templates html files in the templates folder
* Add BASE_DIR in the **TEMPLATES=['DIRS':[BASE_DIR /"templates"]]** dictionary in the settings.py file.
* Now from the app>urls.py call the functions from views.
* These views can return templates by using **render(request, 'index.html')** where 'index.html' is the template name and the name of html file created in the templates directory.

### Pass data from VIEWS to TEMPLATES
* When using views to render templates we can also pass data.
* Create dictionary with variable names as keys and data as values and pass it when rendering the template.
* Create context = ['var1':''] and pass while rendering using: **render(request, 'index.html', context)**
* You can use this dictionary values in the html files of templates. {{var1}} etc
* Similarly VIEWS can extract data from the DATABASE and pass this data in the form of variables to the TEMPLATES.

### python manage.py makemigrations
* detects if any changes have been made to the database schema
* create changes and store in a file
* apply the pending changes created by makeigrations

### python manage.py migrate
* django creates authentication system by default. It doesnt let you login in admin if you try /admin.
* for authentication you need to read/write from the default table created by django for authentication
* `pyton manage.py createsuperuser` db.sqlite3 section adds the superuser you created to the database automatically
* Now if you try to login it works /admin
* You can see all the database tables there. Right now it won't show anything.


### Templates block extension using django
* use extends block to copy whatever in the base.html i.e containing the html code you want to reuse
* In base.html file add blocks to specify where you want to add extra info
* So when you try to extend the base.html file you can mention blocks and can use them to add the functionality to the base file
* The use of blocks says that first let me go and fill in the variables. These are the variables mentioned in the blocks.
* After filling the variables mentioned in the new page. It extends the old page i.r base.html and show the loaded response on the new html file that is extended

### Forms in Templates and sending FORM DATA from TEMPLATES to VIEWS
* Create a form and use method="POST" and action="/something"
* Also add the csrf token from django
* Now when you click the submit button we try to go to the url /something so we go to app>urls.py
* urls.py looks for the path and sends it to the views functions.
* VIEWS now check if the method is POST we add the data to database and then **render** the template

### DATABASE Models
* After creating database we run migrations
* Create models using app>models.py in the form of classes
* For tables create Classes and for Columns in tables create parameters.
* Before running makemigrations register your model in app>admin.py and type your model say 'Contact'
```
from home.models import Contact
# Register your models here.
admin.site.register(Contact)
```
* from app>apps.py copy the class name and add to settings.py in the **INSTALLED_APPS=['home.apps.HomeConfig']**
* now run makemigrations

### Add data from VIEWS to DATABASE using FORMS
* var = request.POST.get('var_name')
* class_obj = Class_name(class_parameter=var)
* class_obj.save
```
from home.models import Contact

def contact(request):
    if request.method == "POST":
        name = request.POST.get('name')
        desc = request.POST.get('desc')
        contact = Contact(name=name, description=desc)
        contact.save()
    return render(request, 'contact.html')
```






