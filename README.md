# Ex02 Django ORM Web Application
## Date: 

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

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Add Vehicle Service</title>
</head>
<body>
  <h1>Add Vehicle Service</h1>

  <form method="post">
    {% csrf_token %}

    <label>
      Owner:
      <input type="text" name="owner" required>
    </label>
    <br><br>

    <label>
      Registration number:
      <input type="text" name="registration_number" required>
    </label>
    <br><br>

    <label>
      Service date:
      <input type="date" name="service_date" required>
    </label>
    <br><br>

    <label>
      Description:
      <textarea name="description"></textarea>
    </label>
    <br><br>

    <button type="submit">Save service record</button>
  </form>
</body>
</html>

## OUTPUT

<img width="703" height="538" alt="Screenshot 2026-12-03 132001" src="https://github.com/user-attachments/assets/430b10e7-7919-40bc-b7b4-122adb4b0f30" />


## RESULT
Thus the program for creating vehicle service Database using ORM hss been executed successfully.
