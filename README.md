# Sistema de Cotización de Servicio Técnico - Equipo 4

Aplicación de escritorio en Java Swing para administrar un catálogo de servicios técnicos (**Preventivos** y **Correctivos**) y calcular cotizaciones según horas de trabajo y modalidad de atención. Desarrollada para la **Sumativa 3 de Programación Avanzada (ISF214)**.

## Funcionalidades principales

* **Gestión de catálogo (CRUD):** Carga inicial desde archivo plano, visualización en tabla, filtrado por código o descripción, adición con validaciones y eliminación previa confirmación.
* **Cotización dinámica:** Cálculo de importe según horas de servicio (1 a 24 hrs) con soporte para modalidad **Normal** (tarifa base) y **Beneficio** (10 % de descuento).
* **Persistencia en archivo:** Sincronización automática en UTF-8 sobre `datos/datos.txt` sin duplicar registros.

## Arquitectura y Patrones de Diseño

* **MVC (Modelo - Vista - Controlador):** Separa la interfaz gráfica (`equipo4.interfaz`), la lógica de negocio (`equipo4.Logica`) y el acceso a datos.
* **DAO (`equipo4.DAO`):** Desacopla la lectura y escritura del archivo `datos/datos.txt` del resto de la aplicación.
* **Factory (`equipo4.factory`):** Centraliza la creación de instancias `ServicioPreventivo` y `ServicioCorrectivo`.
* **POO y Polimorfismo (`equipo4.modelo`):** Jerarquía basada en `ServicioTecnico` que resuelve el cálculo específico de cada subclase mediante una referencia común.
