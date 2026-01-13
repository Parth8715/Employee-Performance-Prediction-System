
# Employee Performance Management System

This repository contains a **simple Django-based Employee Performance Management System** created for learning, internship, and resume purposes.

---

## Tech Stack
- **Language:** Python, JavaScript
- **Framework:** Django
- **Frontend:** HTML5, CSS3, Tailwind CSS, Bootstrap
- **Database:** SQL (SQLite / MySQL)

---

## Project Features
- Add / View / Delete Employees (CRUD)
- HR Dashboard
- Attendance & Task structure (extendable)
- Clean UI using Tailwind + Bootstrap

---

## Django Models
```python
from django.db import models

class Employee(models.Model):
    name = models.CharField(max_length=100)
    email = models.EmailField(unique=True)
    department = models.CharField(max_length=50)
    joining_date = models.DateField()

    def __str__(self):
        return self.name
```
---

## Forms
```python
from django import forms
from .models import Employee

class EmployeeForm(forms.ModelForm):
    class Meta:
        model = Employee
        fields = '__all__'
```
---

## Views
```python
from django.shortcuts import render, redirect
from .models import Employee
from .forms import EmployeeForm

def dashboard(request):
    employees = Employee.objects.all()
    return render(request, 'dashboard.html', {'employees': employees})

def add_employee(request):
    form = EmployeeForm(request.POST or None)
    if form.is_valid():
        form.save()
        return redirect('dashboard')
    return render(request, 'add_employee.html', {'form': form})

def delete_employee(request, id):
    employee = Employee.objects.get(id=id)
    employee.delete()
    return redirect('dashboard')
```
---

## How to Run
```bash
pip install django
python manage.py makemigrations
python manage.py migrate
python manage.py runserver
```
---

## Resume Description
Developed a web-based Employee Performance Management System using Python, Django, SQL, HTML, Tailwind CSS, Bootstrap, and JavaScript.
