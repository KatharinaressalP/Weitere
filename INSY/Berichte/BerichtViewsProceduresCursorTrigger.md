# Views / Procedures / Cursor / Trigger
## Ausgangslage
![alt text](Bilder/1.png)

## Stored Procedures
### GetEmployeesByDepartmentAndCountry:  
Mitarbeiter nach Abteilung und Land filtern. 
Parameter: department_name: IN, county_name: IN 
<br>

![alt text](Bilder/2.png)
![alt text](image.png)
---
### GetAverageSalaryByJob:  
Durchschnittliches Gehalt für einen bestimmten Jobtitel. 
Parameter: job_title: IN 
<br>

![alt text](image-1.png)
![alt text](image-3.png)
![alt text](image-2.png)
---
### GetDepartmentsWithMostEmployees:  
Abteilungen mit den meisten Mitarbeitern. 
Parameter: Anzahl anzuzeigender Abteilungen n: IN 
<br>

![alt text](image-4.png)
---
### GetEmployeesByManager:  
Alle Mitarbeiter eines bestimmten Managers. 
Parameter: manager_ID: IN 
<br>

![alt text](image-5.png)
---
### GetDepartmentsByCountryAndRegion:  
Abteilungen nach Land und Region anzeigen. 
Parameter: region_name: IN, country_name: IN
<br>

![alt text](image-6.png)
---
## Views
### EmployeeDetails:  
Zeigt alle Mitarbeiter mit ihren Abteilungs- und Jobinformationen an. 
<br>

![alt text](image-7.png)
---
### CountryEmployeeCount:  
Zeigt die Anzahl der Mitarbeiter pro Land und Region an. 
<br>

![alt text](image-8.png)
---
### DepartmentLocationDetails:  
Zeigt Abteilungen mit den Standorten und den Ländern an. 
<br>

![alt text](image-9.png)
---
### EmployeeDependents:  
Zeigt Mitarbeiter zusammen mit ihren Abhängigen und deren Beziehungen
<br>

![alt text](image-10.png)
---
### JobSalaryRange:  
Zeigt das höchste und niedrigste Gehalt für jeden Jobtitel an.
<br>

![alt text](image-11.png)

---
## Stored Procedures & Cursor
### Erstellen Sie eine Stored Procedure mit einem inout-Parameter email_list, die mittels Cursor die Email-Adressen aller Employees mit ; getrennt in email_list speichert. 
![alt text](image-12.png)
![alt text](image-13.png)
---
### Erstellen Sie eine Stored Procedure mit einem out-Parameter location_list und eine in Parameter country_id, die mittels Cursor die Attribute der Tabelle locations, die eine entsprechende country_id haben, in einer Liste speichert.
![alt text](image-14.png)
![alt text](image-15.png)

---
## Trigger
### 1. Salary_Update 
a. Ergänzen Sie das ER-Modell um die Tabelle Salary_Update mit folgenden 
Attributen: <br>
    o Salary_Update_ID (PK, Auto increment) <br>
    o Employee_ID <br>
    o Timestamp  <br>
    o old_salary <br>
    o new_salary <br>
    o FK on Employee_ID <br>
b. Erzeugen Sie einen After-Update Row-Level Trigger, der bei Veränderung des 
Mitarbeitergehalts einen Eintrag in der Tabelle Salary_Update erzeugt. 
c. Prüfe den Trigger auf Korrektheit.