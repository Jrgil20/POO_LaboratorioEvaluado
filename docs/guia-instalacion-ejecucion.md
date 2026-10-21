# Guía de Instalación, Compilación y Ejecución

Esta guía detalla los pasos para abrir, compilar y ejecutar el proyecto tanto desde el entorno integrado NetBeans como mediante la línea de comandos con Apache Ant.

---

## 1. Requisitos Previos

- **Java Development Kit (JDK)**: JDK 8 o superior (compatible con OpenJDK 11, 17, 21).
- **IDE Recomendado**: Apache NetBeans (versión 12 o superior) o NetBeans IDE clásico.
- **Herramienta de construcción (opcional)**: Apache Ant 1.10+.

---

## 2. Ubicación del Proyecto en el Repositorio

El proyecto NetBeans se encuentra en la ruta anidada:

```
POO_LaboratorioEvaluado/
└── Documents/
    └── NetBeansProjects/
        └── LaboratorioEvaluado/
            └── LaboratorioEvaluado/   <-- Raíz del proyecto NetBeans (aquí reside build.xml y nbproject/)
```

---

## 3. Ejecución desde NetBeans (Método Recomendado)

Dado que las vistas Swing fueron diseñadas con el **GUI Builder (Matisse)** de NetBeans usando `AbsoluteLayout`, abrir el proyecto directamente en el IDE resuelve automáticamente todas las dependencias del diseñador visual.

1. **Abrir NetBeans**.
2. Ir a **`File` > `Open Project...`**.
3. Navegar hasta la carpeta:
   `Documents/NetBeansProjects/LaboratorioEvaluado/LaboratorioEvaluado`
4. Seleccionar el proyecto identificado por el ícono de taza de café de Java y hacer clic en **Open Project**.
5. Para ejecutar la aplicación:
   - Hacer clic derecho sobre el proyecto > **Run** (o presionar `F6`).
   - O bien, abrir [`LaboratorioEvaluado1.java`](file:///home/jr_g/Develop/POO_LaboratorioEvaluado/Documents/NetBeansProjects/LaboratorioEvaluado/LaboratorioEvaluado/src/laboratorioevaluado1/LaboratorioEvaluado1.java), hacer clic derecho en el editor y seleccionar **Run File** (`Shift + F6`).

---

## 4. Compilación y Ejecución desde la Terminal (Apache Ant)

### 4.1 Consideración sobre `AbsoluteLayout`

Las clases en `laboratorioevaluado1.View` dependen del paquete `org.netbeans.lib.awtextra.AbsoluteLayout`. 

En una instalación típica de NetBeans, esta librería se encuentra en:
```
<DIRECTORIO_NETBEANS>/java/modules/ext/AbsoluteLayout.jar
```

Si se compila de forma aislada sin tener NetBeans configurado en el sistema, es necesario asegurar que dicha librería esté disponible en el classpath del proyecto.

### 4.2 Comandos de Ant

Situarse en la raíz del proyecto NetBeans:

```bash
cd Documents/NetBeansProjects/LaboratorioEvaluado/LaboratorioEvaluado
```

- **Compilar el proyecto**:
  ```bash
  ant compile
  ```

- **Limpiar artefactos previos y compilar**:
  ```bash
  ant clean compile
  ```

- **Ejecutar el proyecto**:
  ```bash
  ant run
  ```

---

## 5. Resolución de Problemas Comunes

### Error: `package org.netbeans.lib.awtextra does not exist`
- **Causa**: Se intentó compilar con `ant` en un entorno de terminal donde no está referenciado el módulo `AbsoluteLayout.jar` provisto por NetBeans.
- **Solución**: Abrir y compilar el proyecto dentro de Apache NetBeans, o bien copiar `AbsoluteLayout.jar` en la carpeta `lib/` del proyecto y registrar la referencia en las propiedades de NetBeans (`nbproject/project.properties`).

### Advertencias sobre `[removal] Integer(int) in Integer has been deprecated`
- **Causa**: El código embebido de JCalendar (`com.toedter`) utiliza constructores que fueron marcados como deprecados en JDK 9+.
- **Impacto**: Son únicamente advertencias de compilación; no impiden la correcta ejecución del sistema en JDKs modernos.
