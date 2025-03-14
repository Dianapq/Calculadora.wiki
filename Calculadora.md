1.Requerimientos Funcionales:
>   •Realizar operaciones de suma, resta, multiplicación y división sin usar operadores aritméticos (+, -, *, /).
  •El usuario debe poder seleccionar la opción de la operación a realiza en la vista.
  •El usuario debe poder ingresar dos números como entrada para las operaciones que lo requieran.
  •La calculadora debe procesar las operaciones con los algoritmos implementados y devolver el resultado correcto.
  •Mostrar el resultado de la operación o error en la operación en la salida estándar.
  •Validar que los valores ingresados sean números enteros y manejar las excepciones tales como la división por cero.
  •Mantener un ciclo continuo para múltiples cálculos hasta que el usuario decida salir.
  •Se debe tener una opción adicional para finalizar la ejecución ya sea usando una tecla o escribiendo salir.
Requerimientos No Funcionales:
  > •Rendimiento: La calculadora debe procesar los resultados en menos de 2 segundo para operaciones.                                  
  •Usabilidad: El programa debe ser fácil de usar, con una interfaz sencilla e intuitiva, con instrucciones claras para cualquier usuario.
  •La aplicación debe poder manejar los errores comunes de condiciones, como entradas no numéricas, números no enteros o división por cero, sin colapsar.
  •Escalabilidad: La arquitectura debe ser modular, permitiendo agregar fácilmente nuevas operaciones sin modificar el flujo principal.

2.Priorización de atributos de calidad.
Baja, media, alta
  •Escalabilidad (ALTA): el sistema debe poder agregar nuevas funciones si se requiere, sin que la base se modifique.
  •Usabilidad (Media): debe ser fácil de usar por los usuarios.
  •Eficiencia (A): debe generar los cálculos de manera rápida y eficiente.

3.Definición de ASR’s. 
  •Entrada y salida estándar: Comunicación con el usuario mediante la consola
  •Gestión de errores: Validación de entradas y manejo de excepciones.
  •Modularidad: Cada operación implementada en funciones independientes.

4.Escenarios de calidad. 

a.El usuario ingresa números válidos de más de 6 dígitos.
  •Fuente: usuario.
  •Estimulo: ingresa una operación matemática de números conformados por más de 6 dígitos.
  •Artefacto: área de cálculo.
  •Ambiente: uso normal sin procesos secundarios.
  •Respuesta: la calculadora procesa y muestra el resultado.
  •Medida de respuesta: el calculo se completa en menos de 2 segundos.
b.El usuario intenta dividir entre cero y el sistema muestra un mensaje de error sin dejar de funcionar:
  •Fuente: usuario.
  •Estímulo: el usuario selecciona la operación de división e ingresa un divisor igual a cero.
  •Artefacto: aplicación de calculadora.
  •Ambiente: entorno de ejecución con entradas y salidas estándar.
  •Respuesta: el sistema detecta la división por cero, muestra un mensaje de error y permite que el usuario realice otra operación sin que el programa se cierre.
  •Medida de respuesta: el mensaje de error aparece en menos de 2 segundos.
  •El programa continúa ejecutándose sin interrupciones ni cierres inesperados.
c.Adición de nueva operación:
  •Fuente: desarrollador del sistema que amplía la funcionalidad de la calculadora.
  •Estímulo: el desarrollador agrega la operación nueva mediante una nueva función, sin modificar las operaciones que ya están implementadas.
  •Artefacto: código fuente de la calculadora.
  •Ambiente: entorno de desarrollo local.
  •Respuesta: la nueva operación se agrega correctamente y la calculadora la reconoce en el menú, permite hacer el cálculo y mostrar el resultado.
  •Medida de respuesta: La nueva operación se agrega sin modificar las funciones que ya existen.
  •El resultado de la operación nueva es preciso.
5.Justificación de decisiones arquitectónicas. 
  •Estructura modular: se elige esta estructura ya que permite tener una arquitectura que sea escalable.
  •Cumplimiento de restricciones: no usar operadores aritméticos y condicionamiento de ciertas operaciones y resultados numéricos.
  •Gestión de errores: para poder validar las entradas, que estas sean correctas y así prevenir fallos en las operaciones.
6.Uso de Github para el versionamiento. 
GitHub: se usará para gestionar el control del proyecto ya que permite almacena el código fuente y la colaboración del equipo.  Permite tener control de versiones y revertir cambios o implementar mejoras.
Estructura:

7.Plan de pruebas unitarias para cada operación. 
  •Suma: verificación de resultados con números positivos, negativos.
  •Resta: se prueban valores negativos, positivos y valores que sean iguales.
  •Multiplicación: se validan multiplicaciones por cero y números grandes.
  •División: evaluar divisiones que son exactas o no y el manejo de división entre el numero cero.

8.Pruebas funcionales para asegurar el correcto ingreso y salida de datos. 
  Entrada de números válida: ingreso de números enteros correctos.
  Entradas inválidas: uso de letras, símbolos, espacios vacíos o excepciones dependiendo de la operación, para estos casos debería mostrar un mensaje de error.
  Selección de operación: que solo se acepten opciones válidas según las mostradas en el menú.

9. Demostración del software en ejecución.
  •Mostrar en consola la selección de operación, ingreso de datos y resultado.
  •Ejecución continua sin reiniciar el programa después de cada cálculo.
  •Finalización del programa cuando el usuario lo indique.

     Calculadora
        1. Suma
        2. Resta
        3. Multiplicación
        4. División
        5. Salir
        Seleccione la operacion que desees realizar elige una opcion entre (1-5): 3
         Ingrese el primer numero: 5
         Ingrese el segundo numero: 0
          Resultado: 0
  
![Prueba](https://github.com/user-attachments/assets/eef70399-8a6f-4f3a-a324-77b0aa0d5cf1)

Código Calculadora sin Operadores Aritméticos

## Calculadora con manejo de errores

def obtener_entero_positivo(mensaje):
    while True:
        try:
            numero = int(input(mensaje))
            if numero > 0:
                return numero
            else:
                print("Dato inválido. Ingrese un número entero positivo.")
        except ValueError:
            print("Dato inválido. Ingrese un número entero positivo.")

## Función de suma
def sumar(a, b):
    while b > 0:
        a += 1 ##Incrementa 'a' directamente
        b -= 1 ##Decrementa 'b' hasta llegar a cero
    return a

## Función de resta
def restar(a, b):
    while b > 0:
        a -= 1
        b -= 1
    return a

## Función de multiplicación
def multiplicar(a, b):
    resultado = 0
    for _ in range(b):
        resultado = sumar(resultado, a)
    return resultado

## Función de división
def dividir(a, b):
    if b == 0:
        print("Error: No se puede dividir por cero.")
        return None
    resultado = 0
    while a >= b:
        a = restar(a, b)
        resultado = sumar(resultado, 1) ##Suma 1 al cociente 
    return resultado

## Función principal
def main():
    while True:
        print("\nCalculadora")
        print("1. Suma")
        print("2. Resta")
        print("3. Multiplicación")
        print("4. División")
        print("5. Salir")
        
        ##Solicita al usuario seleccionar una operación
        opcion = input("Seleccione la operacion que desees realizar elige una opción entre (1-5): ")
        if opcion == '5':
            print("¡Vuelve pronto!")
            break
        elif opcion in ['1', '2', '3', '4']:
            num1 = obtener_entero_positivo("Ingrese el primer número: ")
            num2 = obtener_entero_positivo("Ingrese el segundo número: ")
            
            if opcion == '1':
                print(f"Resultado: {sumar(num1, num2)}")
            elif opcion == '2':
                print(f"Resultado: {restar(num1, num2)}")
            elif opcion == '3':
                print(f"Resultado: {multiplicar(num1, num2)}")
            elif opcion == '4':
                resultado = dividir(num1, num2)
                if resultado is not None:
                    print(f"Resultado: {resultado}")
        else:
            print("Opción no válida. Intente nuevamente.")

if __name__ == "__main__":
##Ejecuta la función principal si el script se ejecuta directamente
    main()