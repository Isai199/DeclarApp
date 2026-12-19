## Project Definition

This is a simple application that displays the information needed to file the monthly tax return for definitive tax payments in Mexico under the technological platforms tax regime. It is intended for use with platforms such as Uber Driver, with the goal of streamlining tax calculations.

The application requires two input values: total earnings (4 weeks) and an XML file, which is used to obtain the income tax (ISR) withheld by the platform and the earnings generated through the intermediary.

Using the collected data, the application calculates the cash earnings.

All information is saved and displayed on a separate screen, allowing users to keep a monthly record of their earnings and tax calculations.

## Technical Specifications

- Developed using Android Studio.
- XML reading system (built into Android).
  - Supports reading three or more XML files simultaneously.
  - Once the required data is entered, ISR and VAT (IVA) calculations are generated.
  - All tax declarations are displayed in a separate Activity.

## Content Overview

- **Main Screen:** Displays two options: Calculate Taxes and View Recorded Monthly Statements.
- **Tax Calculation Screen:** Allows users to enter weekly earnings and upload XML files.
- **Monthly Records Screen:** Displays cash earnings, ISR withheld, intermediary earnings, and the amount payable to the SAT (Mexican Tax Administration Service).

### Principal color
<p align="center">
    <img src="screenshots/da-main-sc.png" width="200">
    <img src="screenshots/da-earnings-sc.png" width="200">
  <img src="screenshots/da-file-picker-sc.png" width="200">
  <img src="screenshots/da-calculate-sc.png" width="200">
  <img src="screenshots/da-list-sc.png" width="200">
  <img src="screenshots/da-month-data-sc.png" width="200">
</p>

### Main Screen
<p align="center">
    <img src="screenshots/da-main.png" width="200">
</p>

### Tax screen(calculate)
<p align="center">
    <img src="screenshots/da-earnings.png" width="200">
    <img src="screenshots/da-show-files.png" width="200">
</p>

#### Upload files

<p align="center">
    <img src="screenshots/da-files-examples.png" width="200">
    <img src="screenshots/da-file-picker.png" width="200">
</p>

### Preview screen
<p align="center">
    <img src="screenshots/da-preview.png" width="200">
    <img src="screenshots/da-save-data.png" width="200">
</p>

### List of tax declarations
<p align="center">
    <img src="screenshots/da-list.png" width="200">
    <img src="screenshots/da-month-data.png" width="200">
</p>

**Spanish section**
## Definicion del proyecto
Es una aplicacion sencilla, que muestra los datos necesarios para hacer la declaracion
mensual para pagos definitvos(Mexico) en el ezquema plataformas tecnologicas, para el uso de 
plataformas como uber driver, su intención es agilizar el calculo.

Necesiata dos valores de entrada, la ganancia total(4 semanas), y el xml, para obtener
el isr retenido por la plataforma, la ganancia por intermedierio.

Con los datos obtendios, se calcula el dinero en efectivo.

Toda la informacion se guarda, para luego mostrala en otra pantalla, y asi llevar un 
registro de los meses.

## Especificaciones tecnicas
- Echo en android studio
- Sistema para lectura de xml(incorporado en android)
    - Puede leer 3 o mas xml, al mismo tiempo
    - Al introducir los datos deseados, se genera el calculo de isr e iva
    - Se visualizan todas las declaraciones en un activity diferente
