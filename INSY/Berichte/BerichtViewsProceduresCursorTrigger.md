# Views / Procedures / Cursor / Trigger
- **Gruppe:** Plasser/Popa
- **Klasse:** 4AHITS

## Ausgangslage
Folgende Datenbank ist in MySQL implementiert:

![alt text](Bilder/1.png)
<br>

Beschreibung der verwendeten Datenbankobjekte
---
Mit Views, Procedures, Cursor und Trigger lässt sich die Logik direkt auf den Datenbankserver verlagern.
* **Views:**
    Sind virtuelle Tabellen, die auf dem Ergebnissatz einer SQL-Anweisung basieren und enthalten Zeilen und Spalten.
* **Procedures:**
    Sind vorkompilierte SQL-Codes, die gespeichert und wiederverwendet werden können.
* **Cursor:**
    Die Syntax ist wie in eingebettetem SQL. Sie sind meistens schreibgeschützt und nicht scroll- bzw. überspringbar.
* **Trigger:**
    Wird als Reaktion auf ein Ereignis definiert. Ein Trigger ist eine spezielle gespeicherte Prozedur, die automatisch ausgeführt wird.

Quellen:

* [MySQL Tutorial (w3schools)](https://www.w3schools.com/mysql/)
* [MySQL Tutorial (TutorialsPoint)](https://www.tutorialspoint.com/mysql)
* [MySQL Dokumentation](https://dev.mysql.com/)

<details>

<summary><h1>Views & Stored Procedures</h1></summary>


<details>

<summary><h2>Stored Procedures</h2></summary>

### GetEmployeesByDepartmentAndCountry:  
Mitarbeiter nach Abteilung und Land filtern. 
Parameter: department_name: IN, county_name: IN 
<br>

![alt text](Bilder/2.png)
![alt text](Bilder/image.png)
---
### GetAverageSalaryByJob:  
Durchschnittliches Gehalt für einen bestimmten Jobtitel. 
Parameter: job_title: IN 
<br>

![alt text](Bilder/image-1.png)
![alt text](Bilder/image-3.png)
![alt text](Bilder/image-2.png)
---
### GetDepartmentsWithMostEmployees:  
Abteilungen mit den meisten Mitarbeitern. 
Parameter: Anzahl anzuzeigender Abteilungen n: IN 
<br>

![alt text](Bilder/image-4.png)
---
### GetEmployeesByManager:  
Alle Mitarbeiter eines bestimmten Managers. 
Parameter: manager_ID: IN 
<br>

![alt text](Bilder/image-5.png)
---
### GetDepartmentsByCountryAndRegion:  
Abteilungen nach Land und Region anzeigen. 
Parameter: region_name: IN, country_name: IN
<br>

![alt text](Bilder/image-6.png)

</details>

<details>


<summary><h2>Views</h2></summary>

### EmployeeDetails:  
Zeigt alle Mitarbeiter mit ihren Abteilungs- und Jobinformationen an. 
<br>

![alt text](Bilder/image-7.png)
---
### CountryEmployeeCount:  
Zeigt die Anzahl der Mitarbeiter pro Land und Region an. 
<br>

![alt text](Bilder/image-8.png)
---
### DepartmentLocationDetails:  
Zeigt Abteilungen mit den Standorten und den Ländern an. 
<br>

![alt text](Bilder/image-9.png)
---
### EmployeeDependents:  
Zeigt Mitarbeiter zusammen mit ihren Abhängigen und deren Beziehungen
<br>

![alt text](Bilder/image-10.png)
---
### JobSalaryRange:  
Zeigt das höchste und niedrigste Gehalt für jeden Jobtitel an.
<br>

![alt text](Bilder/image-11.png)

</details>

</details>

<details>

<summary><h1>Stored Procedures & Cursor</h1></summary>

### Erstellen Sie eine Stored Procedure mit einem inout-Parameter email_list, die mittels Cursor die Email-Adressen aller Employees mit ; getrennt in email_list speichert. 
![alt text](Bilder/image-12.png)
![alt text](Bilder/image-13.png)
---
### Erstellen Sie eine Stored Procedure mit einem out-Parameter location_list und eine in Parameter country_id, die mittels Cursor die Attribute der Tabelle locations, die eine entsprechende country_id haben, in einer Liste speichert.
![alt text](Bilder/image-14.png)
![alt text](Bilder/image-15.png)

---

</details>

<details>

<summary><h1>Trigger</h1></summary>

### 1. Salary_Update 
a. Ergänzen Sie das ER-Modell um die Tabelle Salary_Update mit folgenden 
Attributen: <br>
   > o Salary_Update_ID (PK, Auto increment) <br>
   > o Employee_ID <br>
   > o Timestamp  <br>
   > o old_salary <br>
   > o new_salary <br>
   > o FK on Employee_ID <br>

![alt text](Bilder/image-16.png)
---
b. Erzeugen Sie einen After-Update Row-Level Trigger, der bei Veränderung des 
Mitarbeitergehalts einen Eintrag in der Tabelle Salary_Update erzeugt. 
<br>

![alt text](Bilder/image-17.png)
---
c. Prüfe den Trigger auf Korrektheit.
<br>

![alt text](Bilder/image-18.png)
---
### 2. Department_Change 
a. Ergänzen Sie das ER-Modell um die Tabelle Department_Change mit folgenden 
Attributen: <br>
> o Department_Change_ID (PK, Auto increment) <br>
> o Employee_ID <br>
> o Timestamp <br>
> o Old_Department_ID <br>
> o New_Department_ID <br>

![alt text](Bilder/image-19.png)
---
b. Erzeugen Sie einen After-Update Row-Level Trigger, der bei Veränderung der 
Abteilung eines Mitarbeiters einen Eintrag in der Tabelle Department_Change 
erzeugt. 
<br>

![alt text](Bilder/image-20.png)
---
c. Prüfe den Trigger auf Korrektheit.
<br>

![alt text](Bilder/image-21.png)
### 3. Fire 
a. Ergänzen Sie das ER-Modell um die Tabelle Fired_Employees 
Die Tabelle hat alle Attribute der Tabelle Employees und ein zusätzliches Attribut 
fire_date 
<br>

![alt text](Bilder/image-22.png)
---
b. Erzeugen Sie einen After-Delete Row-Level Trigger, der gelöschte Mitarbeiter in 
die Tabelle Fired_Employees kopiert.
<br>

![alt text](Bilder/image-23.png)
---
Testen:
<br>

![alt text](Bilder/image-24.png)
---

</details>

<details>

<summary><h1>Erkenntnisse & Fazit</h1></summary>

Mit Views und Prozedures kann man sich viel zeit bei Abfragen sparen. Cursor sind praktisch weil sie die Ergebnisse Zeile für Zeile durchgeben. Trigger speichern die Änderungen automatisch was wiederum Arbeit sparrt.
Was mir aufgefallen ist, ist, dass man z.B. die Prozedures immer erst wieder löschen musste bevor man den Code erneut ausprobieren kann. Das ist etwas unpraktisch.

</details>