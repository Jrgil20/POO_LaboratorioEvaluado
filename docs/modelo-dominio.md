# Modelo de Dominio (POO)

Este documento detalla el diseño orientado a objetos del sistema de gestión de medicamentos, especificando contratos, jerarquía de clases, atributos, métodos y reglas de negocio.

---

## 1. Diagrama de Clases

```mermaid
classDiagram
    class Validaciones {
        <<interface>>
        +validarCadenaEsEntero(String cad) boolean
        +validarCadenaEsDouble(String cad) boolean
        +validarLongitudMaximaCadena(String cad, int nLen) boolean
        +validarRangoNumerico(int start, int end, int n) boolean
        +validarCadenaNumericaYRango(String cad, int start, int end) boolean
        +validarFecha(String fecha) boolean
        +validarValorNumerico(String nombreAtributo, int start, int end)* int
        +validarValorNumerico(String nombreAtributo, double start, double end)* double
    }

    class Medicamento {
        <<abstract>>
        #String nombreMedicamento
        #int codigoMedicamento
        #double costoMedicamento
        #double precioVentaPublica
        #int unidadesVendidas
        #int unidadesExistentes
        #String fechaCaducidad
        #int vigenciaMercado
        #int numeroLoteMedicamento
        +solicitarNombreMedicamento() String
        +solicitarFechaCaducidad() String
        #leerDatos()* void
        #mostrarCostoYPrecio()* void
        #calcularPrecioFinal(int porcentajeAdicional)* double
        #mostrarInformacion()* void
        #modificarDatos(int opcion)* void
    }

    class Refrigerado {
        -double tempMinima
        -double tempMaxima
        -int diasRefrigerado
        +getTempMinima() double
        +setTempMinima(double tempMinima) void
        +getTempMaxima() double
        +setTempMaxima(double tempMaxima) void
        +getDiasRefrigerado() int
        +setDiasRefrigerado(int diasRefrigerado) void
        #calcularPrecioFinal(int porcentajeAdicional) double
        #leerDatos() void
        #mostrarInformacion() void
        #modificarDatos(int opcion) void
    }

    class TempAmbiente {
        -ArrayList~String~ lugaresNoAlmacenar
        +getLugaresNoAlmacenar() ArrayList~String~
        +setLugaresNoAlmacenar(ArrayList~String~ lugares) void
        +verificarExistenciaLugarNoAlmacenar(String cad) boolean
        #calcularPrecioFinal(int porcentajeAdicional) double
        #leerDatos() void
        #mostrarInformacion() void
        #modificarDatos(int opcion) void
    }

    Validaciones <|.. Medicamento : implementa
    Medicamento <|-- Refrigerado : extiende
    Medicamento <|-- TempAmbiente : extiende
```

---

## 2. Descripción de Componentes

### 2.1 Interfaz `Validaciones`
Define el contrato para la validación defensiva de datos de entrada.
- **Métodos default**:
  - `validarCadenaEsEntero`: comprueba si una cadena puede convertirse a un entero (`Integer.parseInt`).
  - `validarCadenaEsDouble`: comprueba si una cadena representa un valor de punto flotante (`Double.parseDouble`).
  - `validarLongitudMaximaCadena`: garantiza que una cadena no sobrepase el umbral de caracteres estipulado.
  - `validarRangoNumerico`: verifica inclusión en el intervalo cerrado `[start, end]`.
  - `validarCadenaNumericaYRango`: combina formato numérico con pertenencia de rango.
  - `validarFecha`: valida formato estricto `MM/yyyy` y exige que sea posterior a la fecha actual (`Date.after`).
- **Métodos abstractos**:
  - `validarValorNumerico(nombre, start, end)`: implementado por `Medicamento` para entrada por consola asistida.

### 2.2 Clase Abstracta `Medicamento`
Encapsula los atributos comunes a todo fármaco en el inventario:
- `nombreMedicamento`: Denominación comercial o genérica.
- `codigoMedicamento`: Identificador único (8 dígitos: `10000000` - `99999999`).
- `costoMedicamento`: Costo base de adquisición.
- `precioVentaPublica` (PVP): Precio al consumidor calculado según reglas específicas del tipo de medicamento.
- `unidadesVendidas` y `unidadesExistentes`: Control de stock e inventario.
- `fechaCaducidad`: Caducidad en formato `MM/yyyy`.
- `vigenciaMercado`: Indicador de vigencia comercial (`0` = inactivo, `1` = vigente, `2` = retirado).
- `numeroLoteMedicamento`: Lote de producción (8 dígitos).

---

## 3. Reglas de Negocio y Polimorfismo

### 3.1 Cálculo de Precio de Venta al Público (PVP)

La determinación del PVP difiere según las condiciones de almacenamiento:

#### Medicamento a Temperatura Ambiente (`TempAmbiente`)
Aplica el costo base más el margen de ganancia adicional configurado:
$$\text{PVP} = \text{Costo} + \left(\frac{\text{Porcentaje Adicional} \times \text{Costo}}{100}\right)$$

#### Medicamento Refrigerado (`Refrigerado`)
Por requerir cadena de frío y logística especializada, la regla de negocio impone un **recargo obligatorio del 25%** sobre el costo, adicional al porcentaje de ganancia:
$$\text{PVP} = \text{Costo} + \left(\frac{\text{Porcentaje Adicional} \times \text{Costo}}{100}\right) + \left(\frac{25 \times \text{Costo}}{100}\right)$$

### 3.2 Condiciones de Conservación

- **`Refrigerado`**: Requiere rangos de temperatura controlada (`tempMinima` y `tempMaxima` en °C) y define `diasRefrigerado` (días que tolera una vez abierto el empaque).
- **`TempAmbiente`**: Gestiona una colección `lugaresNoAlmacenar` (por ejemplo: luz directa, humedad, fuentes de calor). Cada lugar ingresado tiene una longitud máxima de 8 caracteres y no admite duplicados.
