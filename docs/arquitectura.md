# Arquitectura y Diseño de Software

Este documento describe la arquitectura técnica del sistema, la organización en capas (MVC), los flujos de interacción y la evolución histórica del código.

---

## 1. Organización del Código (Patrón MVC)

El proyecto implementa una arquitectura orientada al patrón **Modelo - Vista - Controlador (MVC)** bajo Java Swing:

```mermaid
flowchart TD
    subgraph View ["Capa de Vista (Swing GUI)"]
        V_Inicio["Inicio.java"]
        V_Control["PaneldeControl.java"]
        V_Select["SeleccionarTipo.java"]
        V_Forms["VentanaAgregar / Modificar / Eliminar / Leer"]
    end

    subgraph Controller ["Capa de Controlador"]
        C_Main["Controller.java"]
        C_Add["ctrlAgregar.java"]
    end

    subgraph Model ["Capa de Modelo (Dominio)"]
        M_Val["Validaciones (Interfaz)"]
        M_Med["Medicamento (Abstracta)"]
        M_Ref["Refrigerado"]
        M_Temp["TempAmbiente"]
        M_List[("ArrayList en Memoria")]
    end

    V_Inicio -->|Eventos de usuario| C_Main
    V_Forms -->|Eventos de formulario| C_Main
    C_Main -->|Actualiza / Consulta| M_List
    M_List --> M_Ref
    M_List --> M_Temp
    M_Ref --> M_Med
    M_Temp --> M_Med
    M_Med --> M_Val
    C_Main -.->|Refresca datos| View
```

### 1.1 Capas y Responsabilidades

- **`model`** (`laboratorioevaluado1.model`):
  Representa el estado y la lógica de negocio pura. No tiene dependencias con componentes visuales de Swing ni referencias a la interfaz.
- **`View`** (`laboratorioevaluado1.View`):
  Formularios visuales desarrollados con el diseñador de interfaces gráficas de NetBeans (GUI Builder / Matisse). Utiliza componentes estándar de Swing (`JFrame`, `JPanel`, `JButton`, `JTextField`, `JSpinner`) combinados con `AbsoluteLayout` y selectores de fecha `JDateChooser`.
- **`Controller`** (`laboratorioevaluado1.Controller`):
  Implementa listeners (`ActionListener`) para interceptar las acciones del usuario en las vistas, validar y transformar los datos, y aplicar las operaciones sobre las colecciones (`ArrayList<Refrigerado>`, `ArrayList<TempAmbiente>`).

---

## 2. Flujo de Inicialización y Ejecución

El punto de entrada del sistema moderno es la clase [`LaboratorioEvaluado1.java`](file:///home/jr_g/Develop/POO_LaboratorioEvaluado/Documents/NetBeansProjects/LaboratorioEvaluado/LaboratorioEvaluado/src/laboratorioevaluado1/LaboratorioEvaluado1.java):

```mermaid
sequenceDiagram
    autonumber
    participant Main as LaboratorioEvaluado1.main()
    participant V as Inicio (Vista)
    participant VS as SeleccionarTipo (Vista)
    participant C as Controller
    participant M as Model (ArrayLists)

    Main->>V: new Inicio()
    Main->>VS: new SeleccionarTipo()
    Main->>M: new ArrayList<Refrigerado>(), new ArrayList<TempAmbiente>()
    Main->>C: new Controller(view, viewSelection, listRefri, listTemp)
    Main->>C: ctr.iniciar()
    Main->>V: setVisible(true)
    Note over V,C: El usuario interactúa con la interfaz gráfica
```

---

## 3. Coexistencia Histórica: Consola vs. GUI

Dentro del repositorio coexisten dos enfoques correspondientes a distintas etapas del desarrollo:

| Aspecto | Versión Consola (`Menu.java`) | Versión Gráfica (`View/*` + `Controller.java`) |
|---|---|---|
| **Punto de Entrada** | Ejecución estática directa del menú | `LaboratorioEvaluado1.main()` |
| **Entrada de Datos** | `Scanner(System.in)` por consola | Formularios Swing (`JTextField`, `JSpinner`, `JDateChooser`) |
| **Flujo de Navegación** | Menú iterativo por switch en terminal | Múltiples ventanas (`JFrame`) controladas por eventos |
| **Estado actual** | Código legado de referencia funcional | Versión activa y objetivo de desarrollo |

> [!NOTE]
> La clase `menu.java` en el paquete de controladores conserva la implementación completa por terminal con colecciones estáticas y validaciones por consola.

---

## 4. Dependencias y Librerías Externas

- **JCalendar (`com.toedter.calendar`)**: Código fuente de la biblioteca JCalendar integrado directamente en el árbol `src/com/toedter/` para proveer selectores de fecha visuales.
- **AbsoluteLayout (`org.netbeans.lib.awtextra`)**: Librería requerida por los formularios Swing generados por NetBeans con posicionamiento absoluto.
- **JUnit 4 (`lib/junit-4.13.2.jar`) y Hamcrest (`lib/hamcrest-core-1.3.jar`)**: Localizados en la carpeta `lib/` para pruebas unitarias.
