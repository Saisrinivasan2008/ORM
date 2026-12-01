# Ex02 Django ORM Web Application
## Date: 01 - 12 - 2026

## AIM
To develop a Django Application to store and retrieve data from a Vehicle Service Database platform using Object Relational Mapping(ORM).

## DESIGN STEPS

### STEP 1:
Clone the problem from GitHub

### STEP 2:
Create a new app in Django project

### STEP 3:
Enter the code for admin.py and models.py

### STEP 4:
Detect changes and create migration files that describe how to modify the database schema

### STEP 5:
Execute the migration files and update the database schema to match your Django models

### STEP 6:
Create a superuser with full access rights to all models and data through the admin interface.

### STEP 7:
Apply the migration files of the created app to the database

### STEP 8:
Execute Django admin using localhost and create details for 10 entries

## PROGRAM
import django
from datetime import date
from django.conf import settings

settings.configure(
    DATABASES={'default': {'ENGINE': 'django.db.backends.sqlite3', 'NAME': 'vehicle.db'}},
    INSTALLED_APPS=[],
)
django.setup()

from django.db import models, connection
from django.db.models import Sum, Count


# ---------- MODELS ----------
class Customer(models.Model):
    name = models.CharField(max_length=100)
    phone = models.CharField(max_length=15)
    class Meta: app_label = 'service'
    def __str__(self): return self.name


class Vehicle(models.Model):
    customer = models.ForeignKey(Customer, on_delete=models.CASCADE, related_name='vehicles')
    reg_number = models.CharField(max_length=20, unique=True)
    make = models.CharField(max_length=50)
    model = models.CharField(max_length=50)
    class Meta: app_label = 'service'
    def __str__(self): return f"{self.reg_number} ({self.make} {self.model})"


class ServiceRecord(models.Model):
    vehicle = models.ForeignKey(Vehicle, on_delete=models.CASCADE, related_name='services')
    service_date = models.DateField()
    description = models.TextField()
    cost = models.DecimalField(max_digits=10, decimal_places=2)
    status = models.CharField(max_length=15, default='PENDING')
    class Meta: app_label = 'service'
    def __str__(self): return f"{self.vehicle.reg_number} - {self.description}"


# ---------- CREATE TABLES ----------
existing = connection.introspection.table_names()
with connection.schema_editor() as editor:
    for m in (Customer, Vehicle, ServiceRecord):
        if m._meta.db_table not in existing:
            editor.create_model(m)


# ---------- CREATE ----------
c, _ = Customer.objects.get_or_create(name="Arun", phone="9876543210")
v, _ = Vehicle.objects.get_or_create(
    reg_number="TN01AB1234", defaults=dict(customer=c, make="Honda", model="City"))
ServiceRecord.objects.create(vehicle=v, service_date=date.today(), description="Oil change", cost=1500)
ServiceRecord.objects.create(vehicle=v, service_date=date.today(), description="Brake pads", cost=3200)

# ---------- RETRIEVE ----------
print("All records   :", list(ServiceRecord.objects.all()))
print("Pending       :", ServiceRecord.objects.filter(status='PENDING').count())
print("Cost >= 2000  :", list(ServiceRecord.objects.filter(cost__gte=2000)))
print("Arun's cars   :", list(c.vehicles.all()))

# ---------- UPDATE ----------
ServiceRecord.objects.filter(description="Oil change").update(status='COMPLETED')

# ---------- AGGREGATE ----------
print("Total cost    :", ServiceRecord.objects.aggregate(total=Sum('cost'))['total'])
print("Services/car  :", list(Vehicle.objects.annotate(n=Count('services')).values('reg_number', 'n')))

# ---------- DELETE ----------
ServiceRecord.objects.filter(status='COMPLETED', cost__lt=2000).delete()
print("After delete  :", ServiceRecord.objects.count(), "record(s) left")


## OUTPUT

<img width="1542" height="141" alt="Screenshot 2026-12-01 082817" src="https://github.com/user-attachments/assets/ae153988-3338-45fd-95f8-5999c5363332" />


## RESULT
Thus the program for creating vehicle service Database using ORM hss been executed successfully.
