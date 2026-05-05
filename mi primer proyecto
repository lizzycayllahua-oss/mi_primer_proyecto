Proceso CalculadoraFuncional

    Definir opcion Como Entero
    Definir a, b, resultado Como Real

    Escribir "=== CALCULADORA FUNCIONAL ==="
    Escribir "1. Sumar"
    Escribir "2. Restar"
    Escribir "3. Multiplicar"
    Escribir "4. Dividir"
    Escribir "5. Potencia"
    Escribir "6. Raiz cuadrada"
    Escribir "Seleccione una opción:"
    Leer opcion

    Si opcion >= 1 Y opcion <= 5 Entonces
        Escribir "Ingrese el primer número:"
        Leer a
        Escribir "Ingrese el segundo número:"
        Leer b
    Sino
        Escribir "Ingrese un número:"
        Leer a
    FinSi

    Segun opcion Hacer
        1:
            resultado <- Sumar(a, b)
        2:
            resultado <- Restar(a, b)
        3:
            resultado <- Multiplicar(a, b)
        4:
            resultado <- Dividir(a, b)
        5:
            resultado <- Potencia(a, b)
        6:
            resultado <- RaizCuadrada(a)
        De Otro Modo:
            Escribir "Opción no válida"
            resultado <- 0
    FinSegun

    Escribir "Resultado: ", resultado

FinProceso


Funcion r <- Sumar(x, y)
    r <- x + y
FinFuncion

Funcion r <- Restar(x, y)
    r <- x - y
FinFuncion

Funcion r <- Multiplicar(x, y)
    r <- x * y
FinFuncion

Funcion r <- Dividir(x, y)
    Si y = 0 Entonces
        Escribir "Error: no se puede dividir entre cero"
        r <- 0
    Sino
        r <- x / y
    FinSi
FinFuncion

Funcion r <- Potencia(x, y)
    r <- x ^ y
FinFuncion

Funcion r <- RaizCuadrada(x)
    Si x < 0 Entonces
        Escribir "Error: no se puede sacar raíz de un número negativo"
        r <- 0
    Sino
        r <- rc(x)
    FinSi
FinFuncion
