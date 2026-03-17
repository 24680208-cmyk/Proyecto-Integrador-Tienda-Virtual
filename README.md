# 🛒 Tienda Tecnológica con Flet

## Descripción General

Este proyecto es una aplicación desarrollada en Python utilizando el framework Flet. Su objetivo es simular una tienda de productos tecnológicos mediante una interfaz gráfica moderna, interactiva y modular.

La aplicación permite visualizar productos en forma de tarjetas, donde cada una muestra su información y permite interactuar mediante botones.

---

## Objetivo del Proyecto

Aplicar conceptos de:

- Programación orientada a objetos
- Creación de componentes personalizados
- Uso de herencia
- Manejo de eventos
- Organización modular del código

---

## Funcionalidades

- Mostrar productos en tarjetas
- Visualizar imagen, nombre, descripción y precio
- Botón de favoritos ❤️
- Botón para agregar 🛒
- Mensaje dinámico al agregar productos

---

## Arquitectura del Sistema

### Función main

Se encarga de:

- Configurar la ventana
- Crear el texto de estado
- Generar las tarjetas
- Mostrar la interfaz

### Clase TarjetaProducto

Parámetros:
- producto
- texto_estado

Funciones:
- Mostrar información del producto
- Manejar eventos
- Actualizar la interfaz

---

## Uso de Herencia

La clase TarjetaProducto hereda de:

ft.Container

Esto permite crear componentes visuales personalizados.

---

## Flujo de Funcionamiento

1. Se define una lista de productos  
2. Se crea el texto de estado  
3. Se generan las tarjetas  
4. Cada tarjeta muestra su información  
5. Al presionar "Agregar" → aparece mensaje  
6. Al presionar ❤️ → cambia de estado  

---

## Recursos

Las imágenes van en la carpeta:

assets/

Y se configuran con:

ft.app(target=main, assets_dir="assets")

---

## Estructura

tienda-tecnologica/

- main.py  
- README.md  
- requirements.txt  
- assets/  

---

## Instalación

pip install flet

---

## Ejecución

python main.py

---

## Código

    import flet as ft

    productos = [
        {"nombre": "Laptop", "descripcion": "Potente", "precio": 15000, "imagen": "laptop.png"},
        {"nombre": "Mouse", "descripcion": "RGB", "precio": 500, "imagen": "mouse.png"},
        {"nombre": "Teclado", "descripcion": "Mecánico", "precio": 1200, "imagen": "teclado.png"},
        {"nombre": "Audífonos", "descripcion": "HD", "precio": 800, "imagen": "audifonos.png"},
        {"nombre": "Monitor", "descripcion": "24 pulgadas", "precio": 3000, "imagen": "monitor.png"}
    ]

    class TarjetaProducto(ft.Container):
        def __init__(self, producto, texto_estado):
            super().__init__()

            def toggle_fav(e):
                if e.control.icon == ft.Icons.FAVORITE_BORDER:
                    e.control.icon = ft.Icons.FAVORITE
                    e.control.icon_color = ft.Colors.RED
                else:
                    e.control.icon = ft.Icons.FAVORITE_BORDER
                    e.control.icon_color = None
                e.control.update()

            def agregar(e):
                texto_estado.value = f"{producto['nombre']} agregado 🛒"
                texto_estado.update()

            self.content = ft.Column([
                ft.Image(src=producto["imagen"]),
                ft.Text(producto["nombre"]),
                ft.Text(producto["descripcion"]),
                ft.Text(f"${producto['precio']}"),
                ft.Row([
                    ft.IconButton(icon=ft.Icons.FAVORITE_BORDER, on_click=toggle_fav),
                    ft.ElevatedButton("Agregar", on_click=agregar)
                ])
            ])

    def main(page: ft.Page):
        texto_estado = ft.Text("")
        tarjetas = [TarjetaProducto(p, texto_estado) for p in productos]

        page.add(
            ft.Column([
                texto_estado,
                ft.GridView(controls=tarjetas)
            ])
        )

    ft.app(target=main, assets_dir="assets")

---

## requirements.txt

flet

---
## Capturas de Pantalla

### Vista principal
<img width="942" height="526" alt="image" src="https://github.com/user-attachments/assets/9778d449-0ac9-439e-8085-b9e3be672975" />



### Producto agregado
<img width="942" height="525" alt="image" src="https://github.com/user-attachments/assets/925b314a-1ee9-435c-bc2e-e4ac09f4a34a" />


### Favoritos
<img width="942" height="526" alt="image" src="https://github.com/user-attachments/assets/15eb6cc2-e938-4509-94a7-acd90d16eac7" />

---
##  Futuro

- Base de datos  
- API  
- Carrito real  
- Login  

---

## Conclusión

El proyecto demuestra el uso de componentes personalizados, herencia y manejo de eventos en Flet, logrando una aplicación funcional y escalable.
