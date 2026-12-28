# 0487 - Algoritmia, diagramas de flujo y pseudocódigo

## Actividad 1.1 - Pseudocódigo

### Ejercicio 1.1. Número natural
Implementa el pseudocódigo de un algoritmo que informe al usuario de si el valor que ha introducido por teclado es un número natural o no.

ALGORITHM ValorUserNatural 
CONSTANTS: 
  MSG_Enter_A_Number   <- “Enter a natural number: “ 
  MSG_The_Number_Is_Natural <- “The number it’s natural” 
   MSG_The_Number_No_Natural <- “The number is not natural” 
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

### Ejercicio 1.2. Intervalo (5, 50)
Implementa el pseudocódigo de un algoritmo que informe al usuario de si el valor que ha introducido por teclado está dentro del intervalo (5, 50).

ALGORITHM ValorInterval 
CONSTANTS: 
  MSG_Enter_A_Number_Interval <- “Enter a number on the interval (5 to 50): “ 
  MSG_Number_On_Interval <- “The number is on the interval” 
  MSG_Number_Not_On_Interval <- “The number is not on the interval” 
 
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

### Ejercicio 1.3. Intervalo (2, 30) con tres intentos
Implementa el pseudocódigo de un programa que solicite por teclado un número entero que esté dentro del intervalo (2, 30).

El usuario dispondrá de **3 intentos** para introducir un número del intervalo. En caso contrario, el programa indicará que ha perdido y finalizará.

ALGORITHM ValorInterval3Trys 
CONSTANTS: 
   MSG_Enter_A_Number <- “Enter a number entern on the interval (2, 30):  “ 
   MSG_Number_On_Interval <- “The number is on the interval” 
  MSG_Number_Not_On_Interval <- “The number is not on the interval” 
  MSG_You_Lose <- “You Lose” 
VARIABLES: 
  userNumber: INTEGER 
  i: INTEGER 
BEGIN 
  i <- 0 
  WHILE i < 3 DO 
      WRITE MSG_Enter_A_Number  
      READ userNumber 
   IF userNumber > 2 AND userNumber < 30 THEN 
      RITE MSG_Number_On_Interval  
      i <- 4 
   ELSE  
      WRITE MSG_Number_Not_On_Interval  
      i <- i + 1  
   ENDIF 
   ENDWHILE 
   IF i == 3 THEN  
      WRITE YouLose 
   ENDIF 
END

### Ejercicio 1.4. Contar cifras

Implementa el pseudocódigo de un algoritmo que, dado un número natural introducido por teclado, devuelva cuántas cifras tiene ese número.

ALGORITH NumberNatural 
CONSTANTS:  
   MSG_Enter_A_Number <- “Enter a number natural: “ 
   MSG_Number_Figures <- “The number of figures is: “; 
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
      userNumber <- userNumber  DIV 10 
      counter <- counter + 1 
   ENDWHILE 
   WRITE  MSG_Number_Figures , counter
END

### Ejercicio 1.5. Nombre de usuario y contraseña

Implementa el pseudocódigo de un programa que reciba un nombre de usuario y una contraseña.

El programa debe mostrar «Acceso concedido» si el usuario y la contraseña son correctos, o «Acceso denegado» en caso contrario.

El usuario debe ser `root` y la contraseña `toor`.

- Si el usuario y/o la contraseña son incorrectos, debe volver a solicitar el nombre de usuario y la contraseña.
- El usuario dispone de **3 intentos** antes de que el sistema muestre el mensaje: «Este incidente será comunicado». Después, el programa finalizará.

ALGORITHM UserName&Password
CONSTANTS:
   MSG_Enter_User_Name <- “Enter the user name: “
   MSG_Enter_Password <- “Enter the password: “
   MSG_Access_Granted <- “Access Granted”
   MSG_Access_Denied <- “Access Denied”
   MSG_Incident_Reported <- “This incident will be reported”
   user <- “root”
   password <- “toor”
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

### Ejercicio 1.6. Cuota de un club de pádel

Implementa el pseudocódigo de un programa que calcule la cuota que se debe pagar en un club de pádel.

De acuerdo con las condiciones, intenta averiguar qué datos hay que solicitar. Reflexiona sobre si el uso de constantes puede ser beneficioso para el mantenimiento del programa.

- La cuota es de **800 €**.
- Las personas mayores de 65 años tendrán un **40 % de descuento**.
- Las personas menores de 21 años tendrán un **25 % de descuento**.
- El resto de personas tendrán un **10 % de descuento**.

ALGORITHM ClubPadelFee
CONSTANTS:
   MSG_User_Age <- “Enter your age: “
   MSG_Final_Fee <- “The final fee is: “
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
   WRITE MSG_Final_Fee , total
END

### Ejercicio 1.7. Clasificar números

Implementa el pseudocódigo de un programa que reciba números.

1. Solicita al usuario la cantidad de números que quiere introducir. De esta manera, ya sabremos cuántas veces se ejecutará el bucle.
2. Solicita al usuario que introduzca los números.
3. Al finalizar el bucle, el programa debe informar de cuántos números introducidos son:
   - Mayores que 0.
   - Menores que 0.
   - Iguales a 0.

ALGORITHM Numbers
CONSTANTS:
   MSG_Ask_Quantity <- “How many numbers do you want to enter: “
   MSG_Enter_Number <- “Enter a number: “
   MSG_Greather_Than0 <- "Numbers greater than 0: "
   MSG_Less_Than0 <- "Numbers less than 0: "
   MSG_Equal_Than0 <- "Numbers equal to 0: "
VARIABLES:
   userQuantity: INTEGER
   userNumber: INTEGER
   positive: INTEGER
   negative: INTEGER
   zero: INTEGER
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
   WRITE MSG_Greather_Than0 , positive
   WRITE MSG_Less_Than0 , negative
   WRITE MSG_Equal_Than0 , zero
END

### Ejercicio 1.8. Dibujar un triángulo rectángulo

Implementa el pseudocódigo de un programa que solicite al usuario un número entero y muestre por pantalla un triángulo rectángulo cuya altura sea el número introducido.

**Ejemplo de salida si el usuario introduce 5:**

```text
*
**
***
****
*****
```

**Pista:** Puedes utilizar un bucle `FOR` dentro de otro bucle `FOR`. El primer bucle determina la altura del triángulo (en el ejemplo, 5 niveles) y el segundo bucle dibuja los asteriscos de cada nivel.

ALGORITHM DrawTriangle
CONSTANTS:
   MSG_Ask_Number <- “Enter a number: “
VARIABLES:
   userNumber: INTEGER
BEGIN
   WRITE MSG_Ask_Number
   READ userNumber
   FOR i <- 1 TO userNumber DO
      FOR j <- 1 TO i DO
         WRITE “*”
      ENDFOR
      WRITE “ “
   ENDFOR
END

---

## Ampliación

### Ejercicio 8. Validación de fechas

Implementa el pseudocódigo de un programa que reciba como parámetros tres números naturales correspondientes al día, el mes y el año de una fecha, y devuelva un mensaje que indique si se trata de valores válidos para una fecha.

Si algún valor no es correcto, el programa debe informar de qué valor no se ha introducido correctamente.

En nuestro sistema consideraremos válidas las siguientes fechas:

- Los años deben estar comprendidos entre **1600 y 2500**.
- Los meses con 30 días son los meses número **4, 6, 9 y 11**.
- Los meses con 31 días son los meses número **1, 3, 5, 7, 8, 10 y 12**.
- El mes número **2** tendrá un máximo de 29 días.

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