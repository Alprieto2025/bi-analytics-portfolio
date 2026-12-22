# Control operativo y analítica del proceso Detrach

Solución end-to-end para registrar, medir y analizar la reposición fraccionada de artículos en Centro de Distribución (CEDI) cadena de suministro nacional de medicamentos, insumos hospitalarios, cuidado personal, aseo y cosméticos:

captura en app, histórico automatizado, modelo en estrella y dashboard para la dirección del almacén.

**Stack:** Power Apps · SharePoint · Power Automate · Power Query (M) · Power BI (DAX)

---

## 1. Problema

- El detrach (fraccionar y organizar en cajas los artículos que alimentan las ubicaciones de picking) no tenía trazabilidad: no se conocían tiempos reales, rendimientos por presentación ni productividad por cada colaborador.
- Los tiempos de un mismo auxiliar se traslapaban (varias LPN abiertas y cerradas juntas), inflando las horas calculadas.
- La demanda de reposición (órdenes creadas por el WMS) no se podía contrastar con lo realmente ejecutado.
- Las fuentes de datos eran inestables: errores de lectura de listas SharePoint al crecer el volumen y sin histórico conservado.

## 2. Arquitectura

```
Power Apps (captura por turno)
        │
        ▼
Lista SharePoint ──► Power Automate (flujo nocturno)
 (fuente de la app)        │  exporta semana a CSV (UTC)
                           ▼
              Biblioteca SharePoint: CSV semanales
                           │
                           ▼
        Power Query: anexa histórico, convierte UTC → UTC-5,
        normaliza "Sin dato", calcula minutos efectivos
                           │
                           ▼
               Modelo semántico Power BI
                           │
                           ▼
        Dashboard (notas dinámicas DAX, ranking, brecha)
```

Decisiones de diseño:

- **Histórico fuera de la lista:** CSV semanales para evitar los límites de lectura de listas grandes y conservar el análisis mes a mes.
- **Hora en UTC en el origen y conversión única en Power Query:** evita desfases por cambios de horario del sitio.
- **Columnas explícitas en el CSV:** contrato de datos estable entre el flujo y el modelo.
- **Dimensión de calendario independiente de la tabla de hechos:** rango fijo, con festivos y días operativos.

## 3. Modelo en estrella

| Tabla | Tipo | Descripción |
|---|---|---|
| `REP_Registros` | Hechos | 1 fila = 1 LPN procesada (artículo, unidades, auxiliar, entrega, final, turno) |
| `Ordenes_Reposicion` | Hechos | 1 fila = 1 orden de reposición creada |
| `Dim_Calendario` | Dimensión | Mes, semana (inicia en domingo), festivos, días operativos |
| `Dim_Turno` | Dimensión | Mañana / Tarde / Fuera de turno |
| `Dim_Area` | Dimensión | Área de picking |
| `Dim_Clase` | Dimensión | Detrach / Sin detrach |
| `Dim_Detrach` | Dimensión | Maestro de artículos parametrizados para detrach |

Las dimensiones filtran ambas tablas de hechos, lo que permite comparar lo ordenado con lo procesado bajo los mismos filtros (mes, semana, fecha, coordinador, artículo, presentación, área).

## 4. Código clave

**Power Query (M): conversión de zona horaria (ilustrativo)**
```m
// Los CSV guardan la hora en UTC; se convierte una sola vez a hora local (UTC-5)
Convertido = Table.TransformColumns(
    Origen,
    {{"FechaHora_Entrega", each _ - #duration(0, 5, 0, 0), type datetime},
     {"FechaHoraFinal",    each _ - #duration(0, 5, 0, 0), type datetime}}
)
```

**Power Query (M): normalización de registros incompletos (ilustrativo)**
```m
// Se rotulan como "Sin dato" los valores no diligenciados, comparando por contenido
SinDato = Table.TransformColumns(
    Convertido,
    {{"Usuario", each if Text.Contains(_, "no encontrado") then "Sin dato" else _, type text}}
)
```

**Power Query (M): traslape de tiempos**
Cuando un auxiliar recibe varias LPN y las cierra juntas, se agrupan por auxiliar y se calculan los **minutos efectivos** sin doble conteo, usando `Table.Buffer` antes de `Table.Group` para mantener el orden y un refresco estable.

**DAX: demanda parametrizada y brecha**
```dax
Uds Ordenadas (parametrizadas) =
CALCULATE ( [Total Uds Ordenes], Ordenes_Reposicion[Match Maestro] = "Detrach" )

Brecha Art =
[Total Art Procesados] - [Total Art Parametrizados]
```

**DAX: indicador histórico con línea promedio**
```dax
Efectividad Historica =
DIVIDE ( SUM ( Hist[Lineas Completadas] ), SUM ( Hist[Lineas Incorporadas] ) )

Linea Promedio =
CALCULATE ( [Efectividad Historica], ALLSELECTED () )
```

**Power Apps: usuarios activos por turno**
```
CountRows(Distinct(colTurno; Usuario))
```
## 5. Impacto

- **Trazabilidad completa** del proceso por LPN, auxiliar y turno, donde antes no había registro.
- **Corrección del traslape de tiempos:** en un caso de auditoría, las horas de un auxiliar pasaron de 7,9 h a 4,5 h, con una actualización estable de aproximadamente 1 minuto.
- **Automatización del histórico:** un flujo exporta cada semana en unos 40 segundos y sobrescribe sin errores.
- **Hallazgo de gobierno de datos:** la comparación entre lo parametrizado y lo procesado evidenció que el maestro de artículos no reflejaba la operación real. Medir la brecha a nivel de orden, y no por resta de totales, cambió la magnitud del faltante, lo que mejoró la calidad de la decisión.
- **Dashboard de productividad por persona:** concentración de la producción, promedios por persona-día y notas dinámicas generadas con DAX, listas para presentar a la dirección.

## 6. Lecciones aprendidas

- Separar la captura (app y lista) del análisis (CSV e histórico) elimina cuellos de botella y deuda técnica.
- Definir un contrato de columnas y de zona horaria en el origen evita errores difíciles de rastrear.
- Contrastar demanda y ejecución al mismo nivel de granularidad (orden/LPN) evita conclusiones sesgadas.

## 7. Confidencialidad

Los datos, nombres de personas, códigos internos y de la organización fueron omitidos o generalizados. Este repositorio documenta la arquitectura y las técnicas, no información operativa real.
