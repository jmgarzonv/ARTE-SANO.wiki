# Reglas de Programación  

## **Reglas para Controladores (Views)**  
- Toda ruta debe estar asociada a una vista en `views.py`.  
- Las vistas deben retornar un `render(request, template.html, context)`.  

## **Reglas para Modelos**  
- Todos los modelos deben heredar de `models.Model`.  
- Cada modelo debe tener un método `__str__()` para su representación.  

## **Reglas para Templates**  
- Todos los templates deben ser HTML y extender de `base.html`.  
- Deben ubicarse en `app/templates/`.  

## **Reglas para Rutas**  
- Las rutas deben definirse en `urls.py` dentro de `urlpatterns = []`.  
- Usar `path('ruta/', vista, name='nombre_ruta')`.  
