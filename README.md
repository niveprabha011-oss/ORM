# Ex01 Django ORM Web Application
## Date:11.12.2026

## AIM
To develop a Django application to store and retrieve data from a Car Inventory Database using Object Relational Mapping(ORM).

## DESIGN STEPS

### STEP 1:
Clone the problem from GitHub

### STEP 2:
Create a new app in Django project

### STEP 3:
Enter the code for admin.py and models.py

### STEP 4:
Execute Django admin and create details for 10 books

## PROGRAM
'''
admin.py

from django.contrib import admin
from .models import Swiggy,SwiggyAdmin
admin.site.register(Swiggy,SwiggyAdmin)

models.py

from django.db import models
from django.contrib import admin
class Swiggy(models.Model):
    mid=models.IntegerField()
    mname=models.CharField(max_length=100)
    collection=models.IntegerField()
    year=models.IntegerField()
    rating=models.FloatField()

class SwiggyAdmin(admin.ModelAdmin):
    list_display=('mid','mname','collection','year','rating')
'''

## OUTPUT
![alt text](<Screenshot 2026-12-11 190254.png>)



## RESULT
Thus the program for creating car inventory database database using ORM hass been executed successfully
