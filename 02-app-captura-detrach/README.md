# App para captura de datos del proceso Detrach

Aplicación de Power Apps para registrar en tiempo real la reposición fraccionada de artículos en un Centro de Distribución (CEDI) de una cadena de suministro de alcance nacional.

**Stack:** Power Apps · SharePoint · Excel Online · Power Fx

> Los datos que genera la app alimentan el informe descrito en [`01-proceso-detrach`](../01-proceso-detrach).

---

## 1. Problema

- El proceso se ejecutaba sin registro: no existía trazabilidad de qué artículo repuso cada auxiliar, cuándo y en qué cantidad.
- Un registro manual era propenso a errores (usuario o área equivocados, artículos repetidos, datos incompletos).
- La operación necesitaba una herramienta simple, usable en tableta, que no frenara el trabajo del turno.

## 2. Arquitectura

```
CSV maestros (usuarios y artículos)
        │
        ▼
Excel Online: limpieza (Power Query) → tablas Usuarios y Artículos
        │
        ▼
Power Apps (Bienvenida → Registro → En proceso)
        │
        ▼
Lista SharePoint: registros (estado, fecha y hora de entrega y final)
```

Decisiones de diseño:

- **Maestros desacoplados de la app:** los usuarios y artículos se limpian en un libro de Excel Online y la app solo los consume.
- **Dos estados por registro:** "En proceso" al guardar y "Finalizado" al cerrar, con validación de un encargado.
- **Lista indexada:** índices en LPN, estado y fecha de entrega para sostener el rendimiento al crecer el volumen.

## 3. Flujo de uso

| Pantalla | Función |
|---|---|
| Bienvenida | Pantalla de inicio con animación y paso automático |
| Registro | Captura de usuario, artículo y unidades |
| En proceso | Listado de lo entregado, botón Finalizar, corrección de usuario o área e indicadores del turno |

## 4. Validaciones y reglas de negocio

- Una LPN tiene un único registro: no puede repetirse.
- No se guarda si falta algún dato.
- Avisos temporales al usuario tras guardar o ante un error.
- El turno de un registro se define por su fecha y hora de entrega.
- Corrección de usuario o área solo mientras el registro está en proceso.

## 5. Código clave

**Power Fx: usuarios activos por turno (ilustrativo)**

## 6. Impacto

- **Registro en tiempo real** del proceso, antes inexistente: en un turno de mañana de referencia, la app consolidó 271 artículos y 71.202 unidades procesadas por 11 auxiliares activos.
- **Indicador de unidades por hora por auxiliar:** el ranking del turno mostró rendimientos promedio de entre 1.108 y 1.985 unidades por hora entre los seis primeros auxiliares, sobre jornadas efectivas de 5,3 a 5,7 horas.
- **Visibilidad inmediata para el coordinador:** artículos, unidades, auxiliares activos y ranking por turno, sin esperar un informe posterior.
- **Datos con menos errores** gracias a las validaciones en origen (registro único por artículo, campos obligatorios, corrección controlada).
- **Base de datos que habilitó la analítica** y la revisión de la línea base de productividad documentada en [`01-proceso-detrach`](../01-proceso-detrach).

## 7. Confidencialidad

Los datos, nombres de personas y códigos internos fueron omitidos o generalizados.
