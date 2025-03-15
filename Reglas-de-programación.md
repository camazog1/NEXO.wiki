# ⚖️ Reglas de Programación  

## 1. Reglas Generales  
- Todo código debe seguir la **Guía de Estilo de Programación**.  
- Todo nuevo desarrollo debe incluir pruebas básicas para su validación.  
- El código debe ser modular y reutilizable.
- Mantener el código lo mas simple posible.
- No repetir funciones.
- Cada función debe tener un solo objetivo, y debe estar claramente definido.

## 2. Modelos  
- Cada modelo debe extender de `models.Model`.  
- Usar claves foráneas en vez de relaciones directas cuando sea necesario.  
- Definir `__str__` en cada modelo para facilitar su identificación en el admin.  

## 3. Vistas  
- Cada vista debe devolver una respuesta clara y específica.  
- Manejar errores con `try-except` cuando sea necesario.  

## 4. Templates  
- Todos los templates deben ser **HTML** y extender de `base.html`.  
- Usar el sistema de etiquetas de Django (`{% block content %}`) para estructura.  
- Evitar lógica compleja dentro de los templates.  

## 5. Rutas  
- Toda URL debe estar asociada a una vista en `views.py`.  
- Usar `path()` o `re_path()` según sea necesario.  
- Las rutas deben seguir una estructura clara y organizada.  

## 6. Controladores  
- Mantener las funciones lo más simples posible.  
- Usar **decoradores** para restricciones de acceso y permisos.  

## 7. Base de Datos  
- Todas las migraciones deben ser revisadas antes de hacer push.  
- Nunca modificar directamente la base de datos en producción.  
