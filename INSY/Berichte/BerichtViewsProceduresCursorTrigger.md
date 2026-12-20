# Views / Procedures / Cursor / Trigger
- **Gruppe:** Plasser/Popa
- **Klasse:** 4AHITS

## Ausgangslage
Folgende Datenbank ist in MySQL implementiert:

![Datenbankschema](Bilder/1.png)

## Beschreibung der verwendeten Datenbankobjekte
Mit Views, Procedures, Cursor und Trigger lässt sich die Logik direkt auf den Datenbankserver verlagern.

- **Views:** Virtuelle Tabellen, die auf dem Ergebnissatz einer SQL-Anweisung basieren und Zeilen sowie Spalten enthalten.
- **Procedures:** Vorkompilierte SQL-Codes, die gespeichert und wiederverwendet werden können.
- **Cursor:** Die Syntax ähnelt eingebettetem SQL; sie sind meistens schreibgeschützt und nicht scroll- bzw. überspringbar.
- **Trigger:** Werden als Reaktion auf ein Ereignis definiert. Ein Trigger ist eine spezielle gespeicherte Prozedur, die automatisch ausgeführt wird.

**Quellen:**
- [MySQL Tutorial (w3schools)](https://www.w3schools.com/mysql/)
- [MySQL Tutorial (TutorialsPoint)](https://www.tutorialspoint.com/mysql)
- [MySQL Dokumentation](https://dev.mysql.com/)

<details>
<summary><h1>Views &amp; Stored Procedures</h1></summary>

<details>
<summary><h2>Stored Procedures</h2></summary>

<h3>GetEmployeesByDepartmentAndCountry:</h3>
<p>Mitarbeiter nach Abteilung und Land filtern.<br>
Parameter: department_name: IN, county_name: IN</p>
<img src="Bilder/2.png" alt="GetEmployeesByDepartmentAndCountry">
<img src="Bilder/image.png" alt="GetEmployeesByDepartmentAndCountry">
<hr>

<h3>GetAverageSalaryByJob:</h3>
<p>Durchschnittliches Gehalt für einen bestimmten Jobtitel.<br>
Parameter: job_title: IN</p>
<img src="Bilder/image-1.png" alt="GetAverageSalaryByJob">
<img src="Bilder/image-3.png" alt="GetAverageSalaryByJob">
<img src="Bilder/image-2.png" alt="GetAverageSalaryByJob">
<hr>

<h3>GetDepartmentsWithMostEmployees:</h3>
<p>Abteilungen mit den meisten Mitarbeitern.<br>
Parameter: Anzahl anzuzeigender Abteilungen n: IN</p>
<img src="Bilder/image-4.png" alt="GetDepartmentsWithMostEmployees">
<hr>

<h3>GetEmployeesByManager:</h3>
<p>Alle Mitarbeiter eines bestimmten Managers.<br>
Parameter: manager_ID: IN</p>
<img src="Bilder/image-5.png" alt="GetEmployeesByManager">
<hr>

<h3>GetDepartmentsByCountryAndRegion:</h3>
<p>Abteilungen nach Land und Region anzeigen.<br>
Parameter: region_name: IN, country_name: IN</p>
<img src="Bilder/image-6.png" alt="GetDepartmentsByCountryAndRegion">

</details>

<details>
<summary><h2>Views</h2></summary>

<h3>EmployeeDetails:</h3>
<p>Zeigt alle Mitarbeiter mit ihren Abteilungs- und Jobinformationen an.</p>
<img src="Bilder/image-7.png" alt="EmployeeDetails">
<hr>

<h3>CountryEmployeeCount:</h3>
<p>Zeigt die Anzahl der Mitarbeiter pro Land und Region an.</p>
<img src="Bilder/image-8.png" alt="CountryEmployeeCount">
<hr>

<h3>DepartmentLocationDetails:</h3>
<p>Zeigt Abteilungen mit den Standorten und den Ländern an.</p>
<img src="Bilder/image-9.png" alt="DepartmentLocationDetails">
<hr>

<h3>EmployeeDependents:</h3>
<p>Zeigt Mitarbeiter zusammen mit ihren Abhängigen und deren Beziehungen.</p>
<img src="Bilder/image-10.png" alt="EmployeeDependents">
<hr>

<h3>JobSalaryRange:</h3>
<p>Zeigt das höchste und niedrigste Gehalt für jeden Jobtitel an.</p>
<img src="Bilder/image-11.png" alt="JobSalaryRange">

</details>

</details>

<details>
<summary><h1>Stored Procedures &amp; Cursor</h1></summary>

<h3>Stored Procedure mit INOUT-Parameter email_list (Cursor):</h3>
<p>Speichert mittels Cursor die E-Mail-Adressen aller Employees mit <code>;</code> getrennt in <code>email_list</code>.</p>
<img src="Bilder/image-12.png" alt="Procedure email_list Teil 1">
<img src="Bilder/image-13.png" alt="Procedure email_list Teil 2">
<hr>

<h3>Stored Procedure mit OUT-Parameter location_list und IN-Parameter country_id (Cursor):</h3>
<p>Speichert mittels Cursor die Attribute der Tabelle <code>locations</code> mit passender <code>country_id</code> in einer Liste.</p>
<img src="Bilder/image-14.png" alt="Procedure location_list Teil 1">
<img src="Bilder/image-15.png" alt="Procedure location_list Teil 2">

</details>

<details>
<summary><h1>Trigger</h1></summary>

<h3>1. Salary_Update</h3>
<p><strong>a.</strong> Ergänzen Sie das ER-Modell um die Tabelle <code>Salary_Update</code> mit folgenden Attributen:</p>
<ul>
  <li><code>Salary_Update_ID</code> (PK, Auto increment)</li>
  <li><code>Employee_ID</code></li>
  <li><code>Timestamp</code></li>
  <li><code>old_salary</code></li>
  <li><code>new_salary</code></li>
  <li><code>FK on Employee_ID</code></li>
</ul>
<img src="Bilder/image-16.png" alt="Salary_Update ER-Modell">
<hr>

<p><strong>b.</strong> Erzeugen Sie einen After-Update Row-Level Trigger, der bei Veränderung des Mitarbeitergehalts einen Eintrag in der Tabelle <code>Salary_Update</code> erzeugt.</p>
<img src="Bilder/image-17.png" alt="Salary_Update Trigger">
<hr>

<p><strong>c.</strong> Prüfe den Trigger auf Korrektheit.</p>
<img src="Bilder/image-18.png" alt="Salary_Update Test">
<hr>

<h3>2. Department_Change</h3>
<p><strong>a.</strong> Ergänzen Sie das ER-Modell um die Tabelle <code>Department_Change</code> mit folgenden Attributen:</p>
<ul>
  <li><code>Department_Change_ID</code> (PK, Auto increment)</li>
  <li><code>Employee_ID</code></li>
  <li><code>Timestamp</code></li>
  <li><code>Old_Department_ID</code></li>
  <li><code>New_Department_ID</code></li>
</ul>
<img src="Bilder/image-19.png" alt="Department_Change ER-Modell">
<hr>

<p><strong>b.</strong> Erzeugen Sie einen After-Update Row-Level Trigger, der bei Veränderung der Abteilung eines Mitarbeiters einen Eintrag in der Tabelle <code>Department_Change</code> erzeugt.</p>
<img src="Bilder/image-20.png" alt="Department_Change Trigger">
<hr>

<p><strong>c.</strong> Prüfe den Trigger auf Korrektheit.</p>
<img src="Bilder/image-21.png" alt="Department_Change Test">
<hr>

<h3>3. Fire</h3>
<p><strong>a.</strong> Ergänzen Sie das ER-Modell um die Tabelle <code>Fired_Employees</code>. Die Tabelle hat alle Attribute der Tabelle <code>Employees</code> und ein zusätzliches Attribut <code>fire_date</code>.</p>
<img src="Bilder/image-22.png" alt="Fired_Employees ER-Modell">
<hr>

<p><strong>b.</strong> Erzeugen Sie einen After-Delete Row-Level Trigger, der gelöschte Mitarbeiter in die Tabelle <code>Fired_Employees</code> kopiert.</p>
<img src="Bilder/image-23.png" alt="Fired_Employees Trigger">
<hr>

<p><strong>Testen:</strong></p>
<img src="Bilder/image-24.png" alt="Fire Trigger Test">

</details>

<details>
<summary><h1>Erkenntnisse &amp; Fazit</h1></summary>

<p>Mit Views und Procedures kann man sich viel Zeit bei Abfragen sparen. Cursor sind praktisch, weil sie die Ergebnisse Zeile für Zeile durchgehen. Trigger speichern Änderungen automatisch, was wiederum Arbeit spart.</p>
<p>Was mir aufgefallen ist, ist, dass man z. B. die Procedures immer erst wieder löschen musste, bevor man den Code erneut ausprobieren kann. Das ist etwas unpraktisch.</p>

</details>