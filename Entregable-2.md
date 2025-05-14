### **Entregable 2 – Implementación en Django**

**Tópicos especiales en ingeniería de software**
**Nombre del equipo:** Carlos Mazo & Pedro Saldarriaga
**Arquitecto de usabilidad:** Pedro Saldarriaga
**Arquitecto principal:** Carlos Mazo

---

#### 🎯 **Estándares de usabilidad (Rol del arquitecto de usabilidad)**

El arquitecto de usabilidad verificó que la aplicación cumpliera con los siguientes aspectos:

* **Estructura visual uniforme:** Todas las vistas usan una misma base de plantilla (`base.html`) que unifica cabecera, pie de página y menús. Se emplea la misma paleta de colores (#ffffff, #001f17, #003459, #007ea7, #00a8e8), fuentes (Poppins) y estilos. 
* **Formularios consistentes y amigables:** Los formularios están bien estructurados, con validaciones en el servidor y retroalimentación clara. No se borran los campos al detectar errores.
* **Diseño adecuado de campos:** Se utilizaron `select`, `radio buttons`, `textarea`, y `input` de manera coherente.
* **Navegación accesible:** Se implementó un menú superior, y el pie de página.

---

#### 🌐 **Idiomas**

Se implementó soporte para dos idiomas (inglés y español) utilizando el sistema de traducción de Django (`LANGUAGE_CODE`, `gettext_lazy`).

---

#### 🧪 **Pruebas unitarias**

Las pruebas unitarias las hice aprovechando que django soporta esto, e incluso crea un archivo llamado tests.py.

En este creé dos pruebas, ProductModelTest y ProductViewTest.

La primera tiene una configuración inicial que es la que le da los campos para crear un producto de prueba y luego se hace el test para ver si este mismo se creó correctamente.

Y El segundo es similar, tiene un SetUp que crea dos productos base y luego se fija si en la vida product_index si estén los dos productos están en el contexto , que se muestran bien y que están en la búsqueda.

---

#### 📡 **Servicios web implementados**

La API es bastante sencilla, cree una función que trae todos los productos que hay en el programa y desglosa los campos uno por uno, luego lo crea como respuesta JSON con la información de estos productos y finalmente permitimos solicitudes desde cualquier origen.

---

#### 📊 **Inversión de dependencias**

La inversión de dependencias sigue el principio de Solid donde los módulos de alto nivel no deben depender de los módulos de bajo nivel.

Para esto creamos una clase abstracta Report_generatero y dos clases concretas que heredan de esa abstracción.

Y utilizamos report_factory para crear el generador adecuado según el formato solicitado

---

#### 📦 **Despliegue**

El sistema fue desplegado utilizando Docker en AWS (Amazon Web Services). Se construyó una imagen Docker personalizada y se implementó en una instancia EC2. La base de datos se gestiona a través de un RDS (MySQL) ubicado en una subred privada, accesible únicamente desde la instancia EC2 por motivos de seguridad. Los archivos compartidos, como imágenes, se almacenan en EFS (Elastic File System) para asegurar su disponibilidad entre instancias. La instancia EC2 está protegida mediante un grupo de seguridad, conectada a un balanceador de carga (ELB) y forma parte de un grupo de autoescalado con un máximo de dos instancias.

![Arquitectura](https://i.ibb.co/nNzSBqKR/NEXO-Architecture-in-AWS.png)
https://i.ibb.co/nNzSBqKR/NEXO-Architecture-in-AWS.png

---

#### 🌐 **Dominio (opcional)**

No se puso entrar un dominio disponible en dot.tk pero se puede acceder por: http://nexo-loadbalancer-901068940.us-east-1.elb.amazonaws.com/ 

---

#### 🧩 **Mejoras adicionales**

* Carga de archivos (imágenes compartidas entre las instancias).

---

#### 🔗 **Entrega final**

* **Repositorio GitHub:** https://github.com/camazog1/NEXO/tree/develop
* **Wiki:** https://github.com/camazog1/NEXO/wiki
* **Instancia en AWS:** http://nexo-loadbalancer-901068940.us-east-1.elb.amazonaws.com/ 

