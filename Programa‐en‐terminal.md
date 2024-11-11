from sympy import symbols, diff, integrate, sympify, sin, cos, tan, sqrt, exp, log, pi, Ei
from sympy.core.sympify import SympifyError

# Definimos la variable simbólica x que será usada en derivación e integración
x = symbols('x')

def mostrar_ejemplos():
    """Muestra ejemplos de cómo ingresar funciones complejas al programa"""
    print("\nEjemplos de entrada para funciones complejas:")
    print("   - Polinomio: 3*x**2 + 2*x + 1")
    print("   - Raíz cuadrada: sqrt(x)")
    print("   - Función trigonométrica: sin(x), cos(x), tan(x)")
    print("   - Fracción: 1/x o x/(x + 1)")
    print("   - Exponencial: exp(x) para e^x")
    print("   - Logaritmo: log(x)")
    print("   - Constantes: pi para π\n")

def derivar():
    """Solicita al usuario una función y calcula su derivada con soporte para funciones complejas"""
    expresion = input("Introduce la función a derivar (en términos de x): ")
    try:
        funcion = sympify(expresion)
        derivada = diff(funcion, x)
        print("\nResultado de la derivada:", derivada)
        return funcion, derivada
    except SympifyError:
        print("Error: La función ingresada no es válida. Intenta con ejemplos como '3*x**2 + 2*x + 1', 'sqrt(x)', 'sin(x)'.")
        return None, None

def integrar():
    """Solicita al usuario una función y calcula su integral con soporte para funciones complejas"""
    expresion = input("Introduce la función a integrar (en términos de x): ")
    try:
        funcion = sympify(expresion)
        integral = integrate(funcion, x)
        print("\nResultado de la integral:", integral)
        return funcion, integral
    except SympifyError:
        print("Error: La función ingresada no es válida. Intenta con ejemplos como '3*x**2 + 2*x + 1', 'sqrt(x)', 'sin(x)'.")
        return None, None

def explicar_derivada(funcion, resultado):
    """Explica el procedimiento de derivación de manera detallada"""
    print("\n--- Procedimiento detallado para la Derivada ---")
    print(f"Función original: {funcion}")
    print("1. Identificamos los términos de la función y aplicamos las reglas de derivación:")

    for term in funcion.as_ordered_terms():
        derivada_term = diff(term, x)
        print(f"\n   - Derivada del término: '{term}'")
        print("     - Si el término es un polinomio, usamos la regla de potencias: d/dx(x^n) = n*x^(n-1)")
        print(f"     - Resultado parcial de la derivada de '{term}': {derivada_term}")

    print("\n2. Reglas aplicadas en la derivación:")
    print("   - Para 'x^n', la derivada es 'n*x^(n-1)'.")
    print("   - Para 'sin(x)', la derivada es 'cos(x)'.")
    print("   - Para 'ln(x)', la derivada es '1/x'.")
    print("   - Y otras reglas estándar de derivación.")

    print(f"\nResultado final de la derivada: {resultado}")

def explicar_integral(funcion, resultado):
    """Explica el procedimiento de integración de manera detallada"""
    print("\n--- Procedimiento detallado para la Integral ---")
    print(f"Función original: {funcion}")
    print("1. Identificamos los términos de la función y aplicamos las reglas de integración:")

    for term in funcion.as_ordered_terms():
        integral_term = integrate(term, x)
        print(f"\n   - Integral del término: '{term}'")
        print("     - Si el término es un polinomio, usamos la regla de integración: ∫x^n dx = x^(n+1)/(n+1)")
        print(f"     - Resultado parcial de la integral de '{term}': {integral_term}")

    print("\n2. Reglas aplicadas en la integración:")
    print("   - Para 'x^n', la integral es 'x^(n+1)/(n+1)'.")
    print("   - Para funciones trigonométricas como 'sin(x)', la integral es '-cos(x)'.")
    print("   - Para '1/x', la integral es 'log(x)'.")
    print("   - Recuerda que agregamos una constante de integración, C.")

    print(f"\nResultado final de la integral: {resultado}")

def post_operacion_menu(funcion, resultado, operacion):
    """Menú posterior a realizar la derivación o integración"""
    procedimiento_explicado = False  # Controla si ya se ha explicado el procedimiento

    while True:
        print("\n¿Qué deseas hacer ahora?")
        print("1. Volver al inicio")
        print("2. Mostrar el procedimiento")
        print("3. Salir")

        opcion = input("Opción: ")

        if opcion == '1':
            break  # Regresa al menú principal

        elif opcion == '2':
            if not procedimiento_explicado:
                if operacion == "derivada":
                    explicar_derivada(funcion, resultado)
                elif operacion == "integral":
                    explicar_integral(funcion, resultado)
                procedimiento_explicado = True  # Marca que ya se ha explicado la operación
            else:
                print("Ya se ha explicado la operación.")

        elif opcion == '3':
            print("Saliendo del programa...")
            exit()

        else:
            print("Opción no válida, intenta de nuevo.")

def menu():
    """Función principal que muestra el menú y administra la elección del usuario"""
    while True:
        print("\n--- Calculadora de Cálculo Avanzada ---")
        print("Elige una opción:")
        print("1. Derivar")
        print("2. Integrar")
        print("3. Mostrar ejemplos de entrada")
        print("4. Salir")

        opcion = input("Opción: ")

        if opcion == '1':
            funcion, derivada = derivar()
            if funcion and derivada:
                post_operacion_menu(funcion, derivada, "derivada")

        elif opcion == '2':
            funcion, integral = integrar()
            if funcion and integral:
                post_operacion_menu(funcion, integral, "integral")

        elif opcion == '3':
            mostrar_ejemplos()

        elif opcion == '4':
            print("Saliendo del programa...")
            break
        else:
            print("Opción no válida, intenta de nuevo.")

# Ejecuta el menú principal al iniciar el programa
menu()