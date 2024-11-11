import kivy
from kivy.app import App
from kivy.uix.label import Label
from kivy.uix.button import Button
from kivy.uix.textinput import TextInput
from kivy.uix.boxlayout import BoxLayout
from kivy.uix.popup import Popup
from kivy.uix.scrollview import ScrollView
from kivy.uix.gridlayout import GridLayout
from sympy import symbols, diff, integrate, sympify, sin, cos, tan, sqrt, exp, log, pi, Ei
from sympy.core.sympify import SympifyError

kivy.require('1.11.1')  # Requiere al menos la versión 1.11.1 de Kivy

# Definimos la variable simbólica x que será usada en derivación e integración
x = symbols('x')

# Variable para guardar el resultado de la operación
resultado_operacion = None

# Colores y estilo
bg_color = "#f0f0f0"  # Fondo claro
button_color = "#4CAF50"  # Color de botones (verde)
button_hover_color = "#45a049"  # Color cuando el ratón pasa sobre el botón
text_color = "#333333"  # Color de texto oscuro
highlight_color = "#8E44AD"  # Color de resalto para botones activos

# Estilo de fuente
font = ("Arial", 12)

class CalculadoraApp(App):
    
    def build(self):
        self.layout = BoxLayout(orientation='vertical', padding=10, spacing=10)

        self.entry_funcion = TextInput(hint_text="Introduce la función (en términos de x)", multiline=False, font_size=14)
        self.layout.add_widget(self.entry_funcion)

        self.resultado_label = Label(text="Resultado:", color=(1, 1, 1, 1), font_size=14)
        self.layout.add_widget(self.resultado_label)

        self.resultado = Label(text="", color=(1, 1, 1, 1), font_size=14)  # Cambié el color a blanco
        self.layout.add_widget(self.resultado)

        # Botón para derivar
        self.button_derivar = Button(text="Derivar", background_color=(0.4, 0.8, 0.4, 1), font_size=14)
        self.button_derivar.bind(on_press=self.derivar)
        self.layout.add_widget(self.button_derivar)

        # Botón para integrar
        self.button_integrar = Button(text="Integrar", background_color=(0.4, 0.8, 0.4, 1), font_size=14)
        self.button_integrar.bind(on_press=self.integrar)
        self.layout.add_widget(self.button_integrar)

        # Botón para mostrar ejemplos
        self.button_ejemplos = Button(text="Mostrar ejemplos", background_color=(0.4, 0.8, 0.4, 1), font_size=14)
        self.button_ejemplos.bind(on_press=self.mostrar_ejemplos)
        self.layout.add_widget(self.button_ejemplos)

        # Botón para explicar la operación
        self.button_explicar = Button(text="Explicación Detallada", background_color=(0.6, 0.2, 0.6, 1), font_size=14, disabled=True)
        self.button_explicar.bind(on_press=self.explicar_procedimiento)
        self.layout.add_widget(self.button_explicar)

        return self.layout

    # Función para mostrar ejemplos de entrada
    def mostrar_ejemplos(self, instance):
        ventana_ejemplos = Popup(title="Ejemplos de Entrada",
                                 content=Label(text="""
    Ejemplos de entrada para funciones complejas:
    - Polinomio: 3*x**2 + 2*x + 1
    - Raíz cuadrada: sqrt(x)
    - Función trigonométrica: sin(x), cos(x), tan(x)
    - Fracción: 1/x o x/(x + 1)
    - Exponencial: exp(x) para e^x
    - Logaritmo: log(x)
    - Constantes: pi para π
    """),
                                 size_hint=(0.8, 0.8))
        ventana_ejemplos.open()

    # Función para derivar la expresión
    def derivar(self, instance):
        global resultado_operacion
        expresion = self.entry_funcion.text
        try:
            funcion = sympify(expresion)
            derivada = diff(funcion, x)
            resultado_operacion = (funcion, derivada, "derivada")
            self.resultado.text = f"Resultado de la derivada: {derivada}"
            self.button_explicar.disabled = False
        except SympifyError:
            self.show_error("La función ingresada no es válida. Usa una sintaxis como '3*x**2 + 2*x + 1', 'sqrt(x)', 'sin(x)'.")

    # Función para integrar la expresión
    def integrar(self, instance):
        global resultado_operacion
        expresion = self.entry_funcion.text
        try:
            funcion = sympify(expresion)
            integral = integrate(funcion, x)
            resultado_operacion = (funcion, integral, "integral")
            self.resultado.text = f"Resultado de la integral: {integral}"
            self.button_explicar.disabled = False
        except SympifyError:
            self.show_error("La función ingresada no es válida. Usa una sintaxis como '3*x**2 + 2*x + 1', 'sqrt(x)', 'sin(x)'.")

    # Función para mostrar error
    def show_error(self, message):
        popup = Popup(title="Error", content=Label(text=message), size_hint=(0.8, 0.4))
        popup.open()

    # Explicar procedimiento paso a paso de derivada o integral
    def explicar_procedimiento(self, instance):
        if resultado_operacion is None:
            self.show_error("No se ha realizado ninguna operación.")
            return

        funcion, resultado, operacion = resultado_operacion
        explicacion = ""

        if operacion == "derivada":
            explicacion = f"--- Procedimiento detallado para la Derivada ---\nFunción original: {funcion}\n"
            explicacion += "1. Identificamos cada término de la función y aplicamos las reglas de derivación.\n"
            for term in funcion.as_ordered_terms():
                deriv_term = diff(term, x)
                explicacion += f"   - Derivada del término '{term}': aplicando reglas obtenemos '{deriv_term}'.\n"
            explicacion += f"\nResultado final de la derivada: {resultado}."
        elif operacion == "integral":
            explicacion = f"--- Procedimiento detallado para la Integral ---\nFunción original: {funcion}\n"
            explicacion += "1. Identificamos cada término de la función y aplicamos las reglas de integración.\n"
            for term in funcion.as_ordered_terms():
                integral_term = integrate(term, x)
                explicacion += f"   - Integral del término '{term}': aplicando reglas obtenemos '{integral_term}'.\n"
            explicacion += f"\nResultado final de la integral: {resultado}."

        popup = Popup(title="Explicación Detallada", content=Label(text=explicacion), size_hint=(0.8, 0.8))
        popup.open()

if __name__ == "__main__":
    app = CalculadoraApp()
    app.run()

