# Funcionalidades interesantes 

## Productos mas vendidos

### **Descripción**
 Esta funcionalidad muestra una lista de los productos más vendidos, ordenados por la cantidad de compras.

### **Ubicación en el código**
- **Archivo:** `app/views.py`
- **Línea:** 237
- **Modelo:** Producto
- **Implementación en funcion:**
  def productos_mas_vendidos(request)

## Wishlist (Lista de deseos)

### **Descripción**
Los usuarios pueden agregar productos a su lista de deseos para comprarlos después.

### **Ubicación en el código**
- **Archivo:** `app/views.py`
- **Línea:** 248
- **Implementación en funciones:**
  - `obtener_wishlist(request)`: Obtiene la lista de deseos desde la sesión.
  - `guardar_wishlist(request, wishlist)`: Guarda la wishlist en la sesión.
  - `agregar_a_wishlist(request, producto_id)`: Agrega un producto a la wishlist.
  - `eliminar_de_wishlist(request, producto_id)`: Elimina un producto de la wishlist.
  - `ver_wishlist(request)`: Muestra los productos guardados en la wishlist.

## Filtrar por nombre

### **Descripción**
 Permite a los usuarios buscar productos por su nombre a través de un campo de búsqueda.

### **Ubicación en el código**
- **Archivo:** `app/views.py`
- **Línea:** 28
- **Implementación en funcion:**
  def lista_productos(request)

## Filtrar por categoria

### **Descripción**
Permite a los usuarios filtrar los productos según su categoría seleccionada.

### **Ubicación en el código**
- **Archivo:** `app/views.py`
- **Línea:** 24
- **Implementación en funcion:**
  def lista_productos(request)

## Carrito de compras

### **Descripción**
El carrito de compras permite a los usuarios agregar productos y almacenarlos temporalmente antes de proceder con la compra. También calcula el total de la compra basada en los productos añadidos.

### **Ubicación en el código**
- **Archivo:** `app/models.py`
- **Línea:** 48
- **Implementación en funciones:**
  - `class Carrito(models.Model)`: Representa la sesión del carrito y su contenido.
  - `class CarritoItem(models.Model)`: Relaciona productos con el carrito y almacena la cantidad.
