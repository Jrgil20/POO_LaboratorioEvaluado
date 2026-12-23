# Sistema de Gestión de Medicamentos — Laboratorio Evaluado (POO)

Aplicación desarrollada en **Java** bajo el paradigma de **Programación Orientada a Objetos (POO)** y el patrón arquitectónico **Modelo - Vista - Controlador (MVC)**, diseñada para el control y administración de inventario de productos farmacéuticos divididos en medicamentos refrigerados y medicamentos a temperatura ambiente.

---

## 📚 Documentación Técnica Detallada

Para una comprensión profunda de cada aspecto del sistema, consultá los módulos de documentación en la carpeta [`docs/`](docs):

1. **[Modelo de Dominio y Clases](docs/modelo-dominio.md)**  
   Diagrama de clases UML (Mermaid), polimorfismo, interfaz `Validaciones`, fórmulas de cálculo de PVP y reglas de negocio.
2. **[Arquitectura y Diseño MVC](docs/arquitectura.md)**  
   Separación de responsabilidades, componentes de interfaz Swing, flujo de control por eventos y contexto de la versión de consola.
3. **[Guía de Instalación, Compilación y Ejecución](docs/guia-instalacion-ejecucion.md)**  
   Requisitos de JDK, instrucciones para abrir y ejecutar en Apache NetBeans, comandos de Apache Ant y solución de problemas comunes.

---

## 🛠️ Stack Tecnológico

- **Lenguaje**: Java (JDK 8 / 11 / 17 / 21)
- **Interfaz Gráfica**: Java Swing + NetBeans GUI Builder (Matisse) + AbsoluteLayout
- **Componentes Adicionales**: JCalendar (`com.toedter.calendar`) para selección interactiva de fechas
- **Testing**: JUnit 4 (`lib/junit-4.13.2.jar`) y Hamcrest (`lib/hamcrest-core-1.3.jar`)
- **Sistema de Construcción**: Apache Ant integrado con NetBeans (`build.xml`)

---

## 📂 Estructura del Repositorio

```
POO_LaboratorioEvaluado/
├── README.md                                  # Este archivo (visión general del repositorio)
├── docs/                                      # Documentación técnica modular
│   ├── arquitectura.md                        # Diseño MVC y flujos del sistema
│   ├── modelo-dominio.md                      # Diagrama de clases y lógica de negocio
│   └── guia-instalacion-ejecucion.md          # Instrucciones para compilar y ejecutar
├── lib/                                       # Librerías externas (JUnit, Hamcrest)
└── Documents/
    └── NetBeansProjects/
        └── LaboratorioEvaluado/
            └── LaboratorioEvaluado/           # Raíz del proyecto NetBeans
                ├── build.xml                  # Script de compilación de Ant
                ├── nbproject/                 # Configuración del proyecto NetBeans
                └── src/
                    ├── com/toedter/           # Código fuente de JCalendar embebido
                    └── laboratorioevaluado1/  # Paquete principal de la aplicación
                        ├── LaboratorioEvaluado1.java  # Clase principal (main)
                        ├── model/             # Dominio: Medicamento, Refrigerado, TempAmbiente, Validaciones
                        ├── View/              # Vistas gráficas Swing (.java y .form)
                        └── Controller/        # Controladores de eventos e interfaz
```

---

## 🚀 Inicio Rápido

La manera recomendada de ejecutar el proyecto es a través de **Apache NetBeans**:

1. Abrí **Apache NetBeans**.
2. Seleccioná **`File` > `Open Project...`**.
3. Navegá y seleccioná la carpeta:
   ```
   Documents/NetBeansProjects/LaboratorioEvaluado/LaboratorioEvaluado
   ```
4. Presioná **`F6`** (o clic derecho > **Run**) para iniciar la aplicación gráfica.

Para más detalles sobre la ejecución en terminal o resolución de librerías, consultá la [Guía de Instalación y Ejecución](docs/guia-instalacion-ejecucion.md).

---

## 📄 Licencia

El código propio de este proyecto se distribuye bajo la licencia [MIT](LICENSE). El código de terceros embebido de JCalendar (`Documents/NetBeansProjects/LaboratorioEvaluado/LaboratorioEvaluado/src/com/toedter/`) conserva su licencia original GNU LGPL.
