# 0487 – Algoritmia, diagramas de flujo y pseudocódigo

> Repositorio de actividades de la asignatura **0487 – Algoritmia, diagramas de flujo y pseudocódigo**, correspondiente al ciclo formativo de DAM.

---

## 📚 Actividad 1.1 – Pseudocódigo

### 📝 Ejercicio 1.1 – Número natural

**Objetivo:** Implementar un algoritmo que informe al usuario de si el número introducido por teclado es un número natural o no.

```text
ALGORITHM ValorUserNatural
CONSTANTS:
   MSG_Enter_A_Number <- "Enter a natural number: "
   MSG_The_Number_Is_Natural <- "The number is natural"
   MSG_The_Number_No_Natural <- "The number is not natural"
VARIABLES:
   userNumber: INTEGER
BEGIN
   WRITE MSG_Enter_A_Number
   READ userNumber
   IF userNumber >= 0 THEN
      WRITE MSG_The_Number_Is_Natural
   ELSE
      WRITE MSG_The_Number_No_Natural
   ENDIF
END
```

### 📝 Ejercicio 1.2 – Intervalo (5, 50)

**Objetivo:** Comprobar si el número introducido por el usuario pertenece al intervalo abierto (5, 50).

```text
ALGORITHM ValorInterval
CONSTANTS:
   MSG_Enter_A_Number_Interval <- "Enter a number on the interval (5 to 50): "
   MSG_Number_On_Interval <- "The number is on the interval"
   MSG_Number_Not_On_Interval <- "The number is not on the interval"
VARIABLES:
   userNumber: INTEGER
BEGIN
   WRITE MSG_Enter_A_Number_Interval
   READ userNumber
   IF userNumber > 5 AND userNumber < 50 THEN
      WRITE MSG_Number_On_Interval
   ELSE
      WRITE MSG_Number_Not_On_Interval
   ENDIF
END
```

### 📝 Ejercicio 1.3 – Intervalo (2, 30) con tres intentos

**Objetivo:** Solicitar un número entero perteneciente al intervalo abierto (2, 30), permitiendo al usuario un máximo de tres intentos.

Si no consigue introducir un número válido, el programa mostrará un mensaje indicando que ha perdido.

```text
ALGORITHM ValorInterval3Trys
CONSTANTS:
   MSG_Enter_A_Number <- "Enter a number on the interval (2, 30): "
   MSG_Number_On_Interval <- "The number is on the interval"
   MSG_Number_Not_On_Interval <- "The number is not on the interval"
   MSG_You_Lose <- "You Lose"
VARIABLES:
   userNumber: INTEGER
   i: INTEGER
BEGIN
   i <- 0
   WHILE i < 3 DO
      WRITE MSG_Enter_A_Number
      READ userNumber
      IF userNumber > 2 AND userNumber < 30 THEN
         WRITE MSG_Number_On_Interval
         i <- 4
      ELSE
         WRITE MSG_Number_Not_On_Interval
         i <- i + 1
      ENDIF
   ENDWHILE
   IF i == 3 THEN
      WRITE MSG_You_Lose
   ENDIF
END
```

### 📝 Ejercicio 1.4 – Contar cifras

**Objetivo:** Calcular cuántas cifras tiene un número natural introducido por teclado.

```text
ALGORITHM NumberNatural
CONSTANTS:
   MSG_Enter_A_Number <- "Enter a natural number: "
   MSG_Number_Figures <- "The number of figures is: "
VARIABLES:
   userNumber: INTEGER
   counter: INTEGER
BEGIN
   counter <- 0
   WRITE MSG_Enter_A_Number
   READ userNumber
   IF userNumber == 0 THEN
      counter <- 1
   ENDIF
   WHILE userNumber > 0 DO
      userNumber <- userNumber DIV 10
      counter <- counter + 1
   ENDWHILE
   WRITE MSG_Number_Figures, counter
END
```

### 📝 Ejercicio 1.5 – Nombre de usuario y contraseña

**Objetivo:** Implementar un sistema de autenticación que solicite un nombre de usuario y una contraseña.

Las credenciales correctas son:
- Usuario: `root`
- Contraseña: `toor`

El usuario dispone de tres intentos. Si las credenciales son incorrectas, se denegará el acceso. Al agotar los intentos, se mostrará un mensaje de advertencia.

```text
ALGORITHM UserName&Password
CONSTANTS:
   MSG_Enter_User_Name <- "Enter the user name: "
   MSG_Enter_Password <- "Enter the password: "
   MSG_Access_Granted <- "Access Granted"
   MSG_Access_Denied <- "Access Denied"
   MSG_Incident_Reported <- "This incident will be reported"
   user <- "root"
   password <- "toor"
VARIABLES:
   i: INTEGER
   userName: STRING
   userPassword: STRING
BEGIN
   i <- 0
   WHILE i < 3
      WRITE MSG_Enter_User_Name
      READ userName
      WRITE MSG_Enter_Password
      READ userPassword
      IF userName == user AND userPassword == password THEN
         WRITE MSG_Access_Granted
         i <- 4
      ELSE
         WRITE MSG_Access_Denied
         i <- i + 1
      ENDIF
   ENDWHILE
   IF i == 3 THEN
      WRITE MSG_Incident_Reported
   ENDIF
END
```

### 📝 Ejercicio 1.6 – Cuota de un club de pádel

**Objetivo:** Calcular la cuota final de un club de pádel aplicando un descuento según la edad del usuario.

| Edad | Descuento |
|---|---:|
| Mayores de 65 años | 40 % |
| Menores de 21 años | 25 % |
| Resto de edades | 10 % |

La cuota inicial es de **800 €**.

```text
ALGORITHM ClubPadelFee
CONSTANTS:
   MSG_User_Age <- "Enter your age: "
   MSG_Final_Fee <- "The final fee is: "
   Fee <- 800
   DiscountOver65 <- 0.40
   DiscountUnder21 <- 0.25
   DiscountOthers <- 0.10
VARIABLES:
   ageUser: INTEGER
   discount: REAL
   total: REAL
BEGIN
   WRITE MSG_User_Age
   READ ageUser
   IF ageUser > 65 THEN
      discount <- DiscountOver65
   ELSE IF ageUser < 21 THEN
      discount <- DiscountUnder21
   ELSE
      discount <- DiscountOthers
   ENDIF
   total <- Fee - (Fee * discount)
   WRITE MSG_Final_Fee, total
END
```

### 📝 Ejercicio 1.7 – Clasificar números

**Objetivo:** Solicitar una cantidad determinada de números y clasificarlos según sean positivos, negativos o iguales a cero.

Al finalizar, se mostrará el número total de valores de cada categoría.

```text
ALGORITHM Numbers
CONSTANTS:
   MSG_Ask_Quantity <- "How many numbers do you want to enter: "
   MSG_Enter_Number <- "Enter a number: "
   MSG_Greater_Than0 <- "Numbers greater than 0: "
   MSG_Less_Than0 <- "Numbers less than 0: "
   MSG_Equal_Than0 <- "Numbers equal to 0: "
VARIABLES:
   userQuantity: INTEGER
   userNumber: INTEGER
   positive: INTEGER
   negative: INTEGER
   zero: INTEGER
   i: INTEGER
BEGIN
   positive <- 0
   negative <- 0
   zero <- 0
   i <- 0
   WRITE MSG_Ask_Quantity
   READ userQuantity
   FOR i <- 1 TO userQuantity DO
      WRITE MSG_Enter_Number
      READ userNumber
      IF userNumber > 0 THEN
         positive <- positive + 1
      ELSE IF userNumber < 0 THEN
         negative <- negative + 1
      ELSE
         zero <- zero + 1
      ENDIF
   ENDFOR
   WRITE MSG_Greater_Than0, positive
   WRITE MSG_Less_Than0, negative
   WRITE MSG_Equal_Than0, zero
END
```

### 📝 Ejercicio 1.8 – Dibujar un triángulo rectángulo

**Objetivo:** Crear un programa que solicite un número entero y dibuje un triángulo rectángulo de asteriscos cuya altura corresponda al número introducido.

**Ejemplo de salida para una altura de 5:**

```text
*
**
***
****
*****
```

```text
ALGORITHM DrawTriangle
CONSTANTS:
   MSG_Ask_Number <- "Enter a number: "
VARIABLES:
   userNumber: INTEGER
BEGIN
   WRITE MSG_Ask_Number
   READ userNumber
   FOR i <- 1 TO userNumber DO
      FOR j <- 1 TO i DO
         WRITE "*"
      ENDFOR
      WRITE " "
   ENDFOR
END
```

---

## 🚀 Ampliación

### 📝 Ejercicio 8 – Validación de fechas

**Objetivo:** Implementar un algoritmo que compruebe si una fecha introducida mediante tres parámetros (día, mes y año) es válida.

**Condiciones de validación:**

- Los años deben estar comprendidos entre 1600 y 2500.
- Los meses 4, 6, 9 y 11 tienen 30 días.
- Los meses 1, 3, 5, 7, 8, 10 y 12 tienen 31 días.
- El mes 2 tiene un máximo de 29 días.

El programa debe informar de cada valor incorrecto o confirmar que la fecha es válida.

```text
ALGORITHM ValidDate
CONSTANTS:
   MSG_Enter_Day <- "Enter the day: "
   MSG_Enter_Month <- "Enter the month: "
   MSG_Enter_Year <- "Enter the year: "
   MSG_Invalid_Day <- "The day is invalid"
   MSG_Invalid_Month <- "The month is invalid"
   MSG_Invalid_Year <- "The year is invalid"
   MSG_Valid_Date <- "The date is valid"
VARIABLES:
   day: INTEGER
   month: INTEGER
   year: INTEGER
   maxDays: INTEGER
   valid: BOOLEAN
BEGIN
   WRITE MSG_Enter_Day
   READ day
   WRITE MSG_Enter_Month
   READ month
   WRITE MSG_Enter_Year
   READ year
   maxDays <- 0
   valid <- TRUE
   IF year < 1600 OR year > 2500 THEN
      WRITE MSG_Invalid_Year
      valid <- FALSE
   ENDIF
   IF month < 1 OR month > 12 THEN
      WRITE MSG_Invalid_Month
      valid <- FALSE
   ELSE
      IF month == 4 OR month == 6 OR month == 9 OR month == 11 THEN
         maxDays <- 30
      ELSE
         IF month == 2 THEN
            maxDays <- 29
         ELSE
            maxDays <- 31
         ENDIF
      ENDIF
      IF day < 1 OR day > maxDays THEN
         WRITE MSG_Invalid_Day
         valid <- FALSE
      ENDIF
   ENDIF
   IF valid == TRUE THEN
      WRITE MSG_Valid_Date
   ENDIF
END
```

---

## 🛠️ Tecnologías y herramientas
- Git y GitHub para el control de versiones.
- Pseudocódigo para representar algoritmos.
- Diagramas de flujo para visualizar la lógica de los programas.

## 📌 Información
Prácticas realizadas durante el ciclo formativo de **Desarrollo de Aplicaciones Multiplataforma (DAM)**.
