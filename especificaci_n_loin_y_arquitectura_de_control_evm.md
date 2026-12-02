# Integración BIM – Control del Proyecto (EIR + BEP + LOIN + EVM)

## 1. Propósito y Arquitectura Conceptual

**Propósito:** Comunicar la **EDT** (Estructura de Desglose del Trabajo), el **cronograma**, el **presupuesto** y el **Modelo 3D (IFC)** mediante un **sistema de clasificación** único, para generar un *Dashboard* interactivo que permita hacer seguimiento y control a la fase de construcción mediante el **Sistema del Valor Ganado (EVM)**.

Este documento sirve como especificación integral para construir el proyecto desde cero en **Antigravity**, abarcando tanto el marco de gestión de información BIM (**EIR $\rightarrow$ BEP $\rightarrow$ LOIN**) como la generación sintética de:
1. Un archivo **Modelo 3D en formato IFC4** estructurado como si hubiera sido exportado desde **Autodesk Revit** (partiendo del LOIN definido).
2. Tres **tablas independientes** (EDT, Presupuesto y Cronograma).
3. Un **Dashboard de Control EVM** donde todos los módulos se relacionan dinámicamente a través del **Sistema de Clasificación (OmniClass Tabla 21)** y las **Cuentas de Control**.

### 1.1 Flujo de Trabajo BIM e Integración de Datos

El flujo de trabajo sigue el ciclo de gestión de información de la **ISO 19650** conectado con la **ISO 7817-1 (LOIN)** y la gestión de proyectos **EVM**:

```
[1. PROMOTOR] Emite el EIR (¿Qué información necesito, cuándo y para qué?)
       |
       v
[2. CONTRATISTA] Responde con el BEP (¿Cómo, con qué software y quién la produce?)
       |
       v
[3. DEFINICIÓN TÉCNICA] Matriz LOIN (¿Qué geometría, datos y documentos tiene cada elemento?)
       |
       v
[4. EJE INTEGRADOR: EDT]
+-----------------------------------------------+
|                      EDT                      |
|-----------------------+-----------------------|
| Sistema de            | Cuentas de            |
| Clasificación         | Control               |
| (OmniClass Tabla 21)  | (WBS / Paquetes)      |
+-----------+-----------+-----------+-----------+
            |                       |
            +-----------+-----------+
                        | (Llave relacional única)
        +---------------+---------------+
        |               |               |
        v               v               v
+---------------+ +---------------+ +---------------+
|  MODELO 3D    | |  PRESUPUESTO  | |  CRONOGRAMA   |
|  (.ifc)       | |  (Tabla 5D)   | |  (Tabla 4D)   |
| Exportación   | | Codificado    | | Codificado    |
| tipo Revit    | | con OmniClass | | con OmniClass |
+-------+-------+ +-------+-------+ +-------+-------+
        |                 |                 |
        +--------+--------+--------+--------+
                 |                 |
                 v                 v
        [ Validación en CDE ] -> [ DASHBOARD EVM ]
                                 [ Curva S, SPI, ]
                                 [ CPI, Visor 3D ]
```

---

## 2. EIR Básico (Exchange Information Requirements)

Documento emitido por el **Promotor del Proyecto** (Parte que contrata) durante la licitación/preconstrucción para establecer las reglas de juego de la información que debe entregar el **Contratista General**.

### 2.1 Requisitos de Gestión
* **Objetivo del uso BIM:** Seguimiento y control de obra en fase de construcción mediante metodología de Valor Ganado (EVM), integrando alcance (EDT), tiempo (Cronograma), costo (Presupuesto) y geometría (Modelo 3D).
* **Hito de entrega principal:** Fase de **Preconstrucción** (entrega del modelo línea base aprobado antes del inicio de excavaciones) y actualizaciones periódicas semanales durante la ejecución.
* **Sistema de clasificación obligatorio:** **OmniClass Tabla 21 (Elementos)** vinculado 1 a 1 con las Cuentas de Control de la EDT del proyecto.
* **Entorno Común de Datos (CDE):** Todos los entregables (`.ifc`, tablas de presupuesto/cronograma y documentación 2D) deben seguir el flujo de estados ISO 19650: *Trabajo en Curso (WIP) $\rightarrow$ Compartido (Shared) $\rightarrow$ Publicado (Published) $\rightarrow$ Archivado (Archived)*.

### 2.2 Requisitos Técnicos
* **Formato de intercambio:** Obligatorio en formato abierto **IFC4** (*Reference View*). El software de autoría nativa queda a discreción del contratista (en este caso, Autodesk Revit).
* **Sistema de coordenadas:** Origen compartido en $(0, 0, 0)$ con unidades en el Sistema Internacional: longitudes en metros ($\text{m}$), áreas en $\text{m}^2$, volúmenes en $\text{m}^3$ y masas en $\text{kg}$.
* **Regla de cuantificación geométrica:** Cero traslapes de volumen entre elementos estructurales (ej. columnas no deben invadir vigas ni losas) para garantizar que el volumen extraído del IFC coincida exactamente con el presupuesto.
* **Subdivisión constructiva:** Los elementos horizontales de gran área (losa de contrapiso y placa de cubierta) deben modelarse divididos según los frentes o etapas reales de fundida.
* **Nivel de Información Necesaria (LOIN):** Definido obligatoriamente en la **Sección 4** de este documento. No se requiere modelado 3D de acero de refuerzo.

### 2.3 Requisitos Comerciales y de Aceptación
* **Criterios de aprobación del entregable:** El Promotor solo aprobará la línea base de preconstrucción si:
  1. El $100\%$ de las entidades del archivo `.ifc` poseen asignado su código OmniClass Tabla 21 y el conjunto de propiedades `Pset_ControlObra_EVM`.
  2. La suma de cantidades del modelo IFC coincide con las cantidades de la tabla de Presupuesto con una tolerancia máxima de $\pm 0.5\%$.
  3. Cada Cuenta de Control tiene correspondencia exacta en el Modelo 3D, el Presupuesto y el Cronograma.

---

## 3. BEP Básico (BIM Execution Plan)

Documento de respuesta elaborado por el **Contratista General** (Parte contratada principal) detallando **cómo** cumplirá con el EIR del Promotor.

### 3.1 Roles y Responsabilidades BIM
| Rol | Responsable | Funciones Clave en el Flujo |
| :--- | :--- | :--- |
| **Director BIM / BIM Manager** | Contratista General | Asegura el cumplimiento del EIR, configura el mapeo de exportación Revit $\rightarrow$ IFC4 y audita el LOIN. |
| **Modelador BIM Estructural** | Contratista General | Modela el pórtico en Revit sin traslapes, divide los paños de fundida e ingresa parámetros alfanuméricos. |
| **Ingeniero de Control de Proyectos** | Contratista General | Estructura la EDT, asigna códigos OmniClass al Cronograma y Presupuesto, y actualiza avances semanales ($EV$ y $AC$). |
| **Analista Contable / Costos ERP** | Contratista General | Configura los Centros de Costo ERP vinculados 1:1 con la EDT, audita la doble imputación (`Cuenta PUC` + `Centro_Costo_ERP`), controla vales de almacén (`140505`) y registra provisiones semanales (`233595`). |
| **Revisor / Interventor BIM** | Promotor | Verifica la calidad del archivo `.ifc` en el CDE y audita los indicadores del Dashboard EVM. |

### 3.2 Estrategia Tecnológica y Mapeo Revit a IFC4
* **Software de modelado:** Autodesk Revit 2024/2025 (simulado en Antigravity mediante generación directa del esquema IFC4).
* **Exportación IFC4:** Se aplicará un archivo de configuración de exportación personalizado que garantice:
  * Exportación de cantidades base (`BaseQuantities`: `NetVolume`, `NetArea`, `Length`).
  * Exportación de la referencia de clasificación en la entidad estándar `IfcClassificationReference` (OmniClass Tabla 21).
  * Exportación del *Property Set* personalizado `Pset_ControlObra_EVM` con los vínculos a la EDT, Cronograma y Presupuesto.

### 3.3 Plan Maestro de Entregas de Información (MIDP Simplificado)
| Código Entregable | Descripción | Formato | Responsable | Hito |
| :--- | :--- | :--- | :--- | :--- |
| `PRY-CTR-MOD-EST-001` | Modelo 3D Estructural Línea Base | `.ifc` (IFC4) | Modelador BIM | Preconstrucción |
| `PRY-CTR-TAB-EDT-001` | Estructura de Desglose del Trabajo | `.csv` / Tabla | Ing. Control | Preconstrucción |
| `PRY-CTR-TAB-PRE-001` | Presupuesto Línea Base (BAC) | `.csv` / Tabla | Ing. Control | Preconstrucción |
| `PRY-CTR-TAB-CRO-001` | Cronograma Línea Base (PV) | `.csv` / Tabla | Ing. Control | Preconstrucción |
| `PRY-CTR-INF-EVM-00X` | Reporte Semanal de Avance y Costos | Dashboard / JSON | Ing. Control | Construcción (Semanal) |

### 3.4 Integración EIR $\rightarrow$ BEP $\rightarrow$ LOIN
* El **EIR** define el **propósito** (Control EVM) y las **reglas de negocio** (usar OmniClass, sin acero 3D, intercambio en IFC4).
* El **BEP** define el **procedimiento operativo** (quién modela, cómo se divide la geometría, cómo se exportan los *Property Sets* desde Revit y cómo se valida en el CDE).
* El **LOIN** (Sección 4) traduce ambos documentos en una **especificación exacta objeto por objeto**, eliminando ambigüedades entre lo que pide el promotor y lo que modela el contratista.

---

## 4. Especificación LOIN (ISO 7817-1)

### 4.1 Prerrequisitos del LOIN
| Parámetro | Definición |
| :--- | :--- |
| **Proyecto ejemplo** | Pórtico sencillo de concreto reforzado ($5.0\,\text{m} \times 5.0\,\text{m}$ entre ejes) compuesto por zapatas, vigas de cimentación, pedestales, losa de contrapiso, columnas, vigas aéreas y placa de cubierta. |
| **Propósito** | Seguimiento y control de obra (integración EDT, 4D, 5D y 3D bajo metodología EVM). |
| **Hito de entrega** | Preconstrucción (modelo línea base). |
| **Actores** | Solicitante: Promotor / Proveedor: Contratista General. |
| **Materialidad** | Concreto reforzado fundido en sitio. Acero de refuerzo gestionado como dato alfanumérico ($\text{kg}$) y planos 2D. |

### 4.2 Parámetros Alfanuméricos Transversales (`Pset_ControlObra_EVM`)
Obligatorios en el $100\%$ de las entidades del archivo `.ifc`:
* `Codigo_OmniClass`: Llave principal de clasificación (Tabla 21).
* `Codigo_EDT`: Código jerárquico de la EDT.
* `Cuenta_Control`: Agrupador financiero y de programación.
* `ID_Actividad`: Vínculo con el Cronograma (4D).
* `Codigo_Item_Presupuesto`: Vínculo con el Presupuesto (5D).
* `Centro_Costo_ERP`: Vínculo 1 a 1 con el Centro de Costo del sistema contable ERP (ej. `PRY001-CC01.1`) para trazabilidad hacia el PUC colombiano.
* `Frente_Fundida`: Sector o etapa de vaciado (ej. `Frente_01`, `Frente_02`).
* `Estado_Ejecucion`: `Planificado` | `En_Proceso` | `Ejecutado`.
* `Porcentaje_Avance`: Valor numérico entre $0$ y $100$.

### 4.3 Matriz LOIN por Elemento Constructivo

| Elemento | Entidad IFC4 | Código OmniClass (Tabla 21) | Información Geométrica | Información Alfanumérica Específica | Documentación Vinculada |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Zapata** | `IfcFooting` (`PAD_FOOTING`) | `21-01 10 10 10` | **Detalle:** Volumen neto exacto.<br>**Dimensión:** 3D.<br>**Ubicación:** $(X, Y, Z)$ y cota de desplante.<br>**Apariencia:** Simbólica por estado. | $f'_c = 21\,\text{MPa}$, Volumen neto ($\text{m}^3$), Peso acero ($\text{kg}$). | Plano despiece zapatas, protocolo excavación. |
| **Viga de cimentación** | `IfcBeam` (`BEAM`) | `21-01 10 10 30` | **Detalle:** Sección exacta, descontada en uniones con pedestales.<br>**Dimensión:** 3D.<br>**Ubicación:** Ejes y cota inferior/superior. | $f'_c = 21\,\text{MPa}$, Sección ($b \times h$), Longitud ($\text{m}$), Volumen ($\text{m}^3$), Acero ($\text{kg}$), Formaleta ($\text{m}^2$). | Cuadro de despiece de vigas de cimentación. |
| **Pedestal** | `IfcColumn` (`COLUMN`) | `21-01 10 10 40` | **Detalle:** Desde cara superior de zapata hasta nivel $0.00$.<br>**Dimensión:** 3D.<br>**Ubicación:** Intersección de ejes. | $f'_c = 21\,\text{MPa}$, Sección ($b \times h$), Volumen ($\text{m}^3$), Acero ($\text{kg}$), Formaleta ($\text{m}^2$). | Detalle conexión zapata-pedestal, replanteo. |
| **Losa de contrapiso** | `IfcSlab` (`BASESLAB`) | `21-01 40 10 10` | **Detalle:** Espesor real, **subdividida en 2 paños de fundida**.<br>**Dimensión:** 3D.<br>**Ubicación:** Nivel $0.00$. | $f'_c = 21\,\text{MPa}$, Área ($\text{m}^2$), Volumen ($\text{m}^3$), Malla electrosoldada ($\text{kg}$). | Plano de juntas constructivas, compactación. |
| **Columna** | `IfcColumn` (`COLUMN`) | `21-02 10 10 10` | **Detalle:** Sección exacta de nivel $0.00$ a $3.00$, sin traslapes.<br>**Dimensión:** 3D.<br>**Ubicación:** Intersección de ejes. | $f'_c = 28\,\text{MPa}$, Sección ($b \times h$), Volumen ($\text{m}^3$), Acero ($\text{kg}$), Formaleta ($\text{m}^2$). | Cuadro de columnas, protocolo de aplome. |
| **Viga aérea** | `IfcBeam` (`BEAM`) | `21-02 10 20 10` | **Detalle:** Sección exacta, longitud libre entre caras de columnas.<br>**Dimensión:** 3D.<br>**Ubicación:** Ejes y nivel cubierta. | $f'_c = 28\,\text{MPa}$, Sección ($b \times h$), Volumen ($\text{m}^3$), Acero ($\text{kg}$), Formaleta ($\text{m}^2$). | Planos de despiece de vigas aéreas. |
| **Placa de cubierta** | `IfcSlab` (`ROOF`) | `21-02 10 20 30` | **Detalle:** Espesor real, **subdividida en 2 paños de fundida**.<br>**Dimensión:** 3D.<br>**Ubicación:** Nivel $+3.00$ a $+3.15$. | $f'_c = 28\,\text{MPa}$, Sistema maciza, Área ($\text{m}^2$), Volumen ($\text{m}^3$), Acero ($\text{kg}$). | Plano de armado cubierta, impermeabilización. |

---

## 5. Especificación Geométrica del Modelo 3D en IFC4 (Para Generación en Antigravity)

Para que Antigravity genere un archivo `.ifc` válido (simulando la exportación de Autodesk Revit) con **24 elementos exactos y cero traslapes**, se define un pórtico de 1 vano con ejes en $X = \{0.0, 5.0\}\,\text{m}$ y $Y = \{0.0, 5.0\}\,\text{m}$:

### 5.1 Jerarquía Espacial IFC
* `IfcProject`: `PRY-001 - Portico Concreto Reforzado`
  * `IfcSite`: `Lote Proyecto`
    * `IfcBuilding`: `Estructura Portico`
      * `IfcBuildingStorey` (`Nivel -1.40 - Cimentacion`): Zapatas, Pedestales, Vigas de Cimentación.
      * `IfcBuildingStorey` (`Nivel 0.00 - Piso 1`): Losa de Contrapiso, Columnas.
      * `IfcBuildingStorey` (`Nivel +3.00 - Cubierta`): Vigas Aéreas, Placa de Cubierta.

### 5.2 Dimensiones y Cantidades Exactas (Sin Traslapes)
| Elemento | Cantidad | Dimensiones Unitarias ($L \times A \times H$) | Elevación $Z$ ($\text{m}$) | Volumen Unitario ($\text{m}^3$) | Volumen Total ($\text{m}^3$) | Área Total ($\text{m}^2$) | Acero Est. ($\text{kg}$) |
| :--- | :---: | :--- | :---: | :---: | :---: | :---: | :---: |
| **Zapatas** (`Z1`-`Z4`) | 4 | $1.50 \times 1.50 \times 0.40\,\text{m}$ | $-1.40$ a $-1.00$ | $0.900$ | $3.600$ | — | $324$ |
| **Pedestales** (`P1`-`P4`) | 4 | $0.40 \times 0.40 \times 1.00\,\text{m}$ | $-1.00$ a $0.00$ | $0.160$ | $0.640$ | — | $77$ |
| **Vigas de cimentación** (`VC1`-`VC4`) | 4 | $4.60 \times 0.30 \times 0.40\,\text{m}$ | $-0.40$ a $0.00$ | $0.552$ | $2.208$ | — | $265$ |
| **Losa de contrapiso** (`LC1`-`LC2`) | 2 | $4.70 \times 2.35 \times 0.12\,\text{m}$ | $-0.12$ a $0.00$ | $1.325$ | $2.651$ | $22.09$ | $110$ |
| **Columnas** (`C1`-`C4`) | 4 | $0.35 \times 0.35 \times 3.00\,\text{m}$ | $0.00$ a $+3.00$ | $0.368$ | $1.470$ | — | $220$ |
| **Vigas aéreas** (`VA1`-`VA4`) | 4 | $4.65 \times 0.30 \times 0.40\,\text{m}$ | $+2.60$ a $+3.00$ | $0.558$ | $2.232$ | — | $290$ |
| **Placa de cubierta** (`PC1`-`PC2`) | 2 | $5.35 \times 2.675 \times 0.15\,\text{m}$ | $+3.00$ a $+3.15$ | $2.147$ | $4.293$ | $28.62$ | $430$ |
| **TOTALES** | **24** | — | — | — | **$17.094\,\text{m}^3$** | **$50.71\,\text{m}^2$** | **$1,716\,\text{kg}$** |

---

## 6. Tablas Independientes Relacionadas por Sistema de Clasificación

Las siguientes tres tablas deben construirse como entidades independientes en Antigravity, enlazadas estrictamente mediante `Codigo_OmniClass` y `Cuenta_Control`.

### 6.1 Tabla 1: EDT (Estructura de Desglose del Trabajo)
| Código EDT | Nivel | Cuenta de Control | Sistema de Clasificación (OmniClass Tabla 21) | Descripción del Paquete de Trabajo |
| :--- | :---: | :--- | :--- | :--- |
| `1.0` | 1 | `CC-00` | `21-00 00 00` | Construcción Pórtico en Concreto Reforzado |
| `1.1` | 2 | `CC-01` | `21-01 00 00` | **Subestructura (Cimentación y Contrapiso)** |
| `1.1.1` | 3 | `CC-01.1` | `21-01 10 10 10` | Zapatas aisladas en concreto reforzado |
| `1.1.2` | 3 | `CC-01.2` | `21-01 10 10 40` | Pedestales de cimentación |
| `1.1.3` | 3 | `CC-01.3` | `21-01 10 10 30` | Vigas de cimentación |
| `1.1.4` | 3 | `CC-01.4` | `21-01 40 10 10` | Losa de contrapiso (2 paños) |
| `1.2` | 2 | `CC-02` | `21-02 00 00` | **Superestructura (Pórtico y Cubierta)** |
| `1.2.1` | 3 | `CC-02.1` | `21-02 10 10 10` | Columnas estructurales |
| `1.2.2` | 3 | `CC-02.2` | `21-02 10 20 10` | Vigas aéreas de cubierta |
| `1.2.3` | 3 | `CC-02.3` | `21-02 10 20 30` | Placa maciza de cubierta (2 paños) |

### 6.2 Tabla 2: Presupuesto Línea Base (5D - Valores en USD para ejemplo)
| Ítem Presupuesto | Cuenta de Control | Código OmniClass | Descripción (Incluye concreto, acero y formaleta) | Unidad | Cantidad (desde IFC) | Precio Unitario (USD) | Costo Total / BAC (USD) |
| :--- | :--- | :--- | :--- | :---: | :---: | :---: | :---: |
| `PRE-01` | `CC-01.1` | `21-01 10 10 10` | Concreto reforzado zapatas $f'_c = 21\,\text{MPa}$ | $\text{m}^3$ | $3.600$ | $\$380.00$ | $\$1,368.00$ |
| `PRE-02` | `CC-01.2` | `21-01 10 10 40` | Concreto reforzado pedestales $f'_c = 21\,\text{MPa}$ | $\text{m}^3$ | $0.640$ | $\$450.00$ | $\$288.00$ |
| `PRE-03` | `CC-01.3` | `21-01 10 10 30` | Concreto reforzado vigas cimentación $f'_c = 21\,\text{MPa}$ | $\text{m}^3$ | $2.208$ | $\$420.00$ | $\$927.36$ |
| `PRE-04` | `CC-01.4` | `21-01 40 10 10` | Losa de contrapiso $e=0.12\,\text{m}$ con malla | $\text{m}^2$ | $22.090$ | $\$48.00$ | $\$1,060.32$ |
| `PRE-05` | `CC-02.1` | `21-02 10 10 10` | Concreto reforzado columnas $f'_c = 28\,\text{MPa}$ | $\text{m}^3$ | $1.470$ | $\$520.00$ | $\$764.40$ |
| `PRE-06` | `CC-02.2` | `21-02 10 20 10` | Concreto reforzado vigas aéreas $f'_c = 28\,\text{MPa}$ | $\text{m}^3$ | $2.232$ | $\$490.00$ | $\$1,093.68$ |
| `PRE-07` | `CC-02.3` | `21-02 10 20 30` | Placa maciza de cubierta $e=0.15\,\text{m}$ $f'_c = 28\,\text{MPa}$ | $\text{m}^2$ | $28.620$ | $\$85.00$ | $\$2,432.70$ |
| **TOTAL BAC** | — | — | **Presupuesto Total Línea Base** | — | — | — | **$\$7,934.46$** |

### 6.3 Tabla 3: Cronograma Línea Base (4D - Duración 6 Semanas)
| ID Actividad | Cuenta de Control | Código OmniClass | Actividad | Predecesora | Semana Inicio | Semana Fin | Duración (Sem) | Valor Planificado $PV$ (USD) |
| :--- | :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| `ACT-01` | `CC-01.1` | `21-01 10 10 10` | Construcción de Zapatas (`Z1`-`Z4`) | — | 1 | 1 | 1 | $\$1,368.00$ |
| `ACT-02` | `CC-01.2` | `21-01 10 10 40` | Construcción de Pedestales (`P1`-`P4`) | `ACT-01` | 2 | 2 | 1 | $\$288.00$ |
| `ACT-03` | `CC-01.3` | `21-01 10 10 30` | Vigas de Cimentación (`VC1`-`VC4`) | `ACT-02` | 2 | 3 | 2 | $\$927.36$ |
| `ACT-04` | `CC-01.4` | `21-01 40 10 10` | Losa de Contrapiso (`LC1`-`LC2`) | `ACT-03` | 3 | 4 | 2 | $\$1,060.32$ |
| `ACT-05` | `CC-02.1` | `21-02 10 10 10` | Construcción de Columnas (`C1`-`C4`) | `ACT-04` | 4 | 4 | 1 | $\$764.40$ |
| `ACT-06` | `CC-02.2` | `21-02 10 20 10` | Vigas Aéreas (`VA1`-`VA4`) | `ACT-05` | 5 | 5 | 1 | $\$1,093.68$ |
| `ACT-07` | `CC-02.3` | `21-02 10 20 30` | Placa de Cubierta (`PC1`-`PC2`) | `ACT-06` | 5 | 6 | 2 | $\$2,432.70$ |

---

## 7. Requerimientos del Dashboard de Control EVM (Para Antigravity)

### 7.1 Motor de Cálculo del Sistema del Valor Ganado (EVM)
El artefacto debe calcular en tiempo real los siguientes indicadores a nivel de proyecto y filtrados por Cuenta de Control / OmniClass:

* **Valor Planificado ($PV$):** Presupuesto autorizado asignado al trabajo programado hasta la semana de corte.
* **Valor Ganado ($EV$):** Suma del presupuesto de cada elemento/actividad multiplicado por su porcentaje de avance físico real:
  $$EV = \sum (BAC_i \times \%Avance_i)$$
* **Costo Real ($AC$):** Costo real incurrido y registrado en obra hasta la semana de corte.
* **Variación de Costo ($CV$) y de Cronograma ($SV$):**
  $$CV = EV - AC \qquad ; \qquad SV = EV - PV$$
* **Índices de Desempeño de Costo ($CPI$) y de Cronograma ($SPI$):**
  $$CPI = \frac{EV}{AC} \qquad ; \qquad SPI = \frac{EV}{PV}$$
* **Estimación a la Conclusión ($EAC$) y Estimación hasta Concluir ($ETC$):**
  $$EAC = \frac{BAC}{CPI} \qquad ; \qquad ETC = EAC - AC$$

### 7.2 Reglas de Interactividad en el Artefacto
1. **Generador y Descargador de IFC4:** Botón para generar y descargar el archivo `Portico_EVM_LOIN.ifc` con los 24 elementos, sus geometrías exactas, `IfcClassificationReference` (OmniClass) y `Pset_ControlObra_EVM`.
2. **Visor 3D Interactivo:** Renderizado 3D del pórtico donde cada elemento se colorea dinámicamente según su estado (`Gris` = Planificado, `Amarillo` = En proceso, `Verde` = Ejecutado en tiempo/costo, `Rojo` = Atraso o sobrecosto $SPI < 1$ o $CPI < 1$).
3. **Selección Bidireccional (Cross-Filtering):** Al hacer clic en un elemento 3D (ej. `Columna C1`), el Dashboard debe resaltar automáticamente su fila correspondiente en la **EDT**, el **Presupuesto**, el **Cronograma** y mostrar su ficha de propiedades **LOIN / IFC**.
4. **Simulador de Cortes Semanales:** Control deslizante (Semana 1 a Semana 6) y tabla editable de `% de Avance` y `Costo Real (AC)` para ver cómo cambia en vivo la **Curva S ($PV$, $EV$, $AC$)**, los KPIs ($SPI$, $CPI$, $EAC$) y los colores del modelo 3D.
5. **Pestaña de Gobernanza BIM:** Vista consultable dentro del mismo Dashboard que muestre el resumen del **EIR**, el **BEP** y la **Matriz LOIN**, evidenciando la trazabilidad completa del flujo BIM.

---

## 8. Integración Contable con el PUC de Colombia (Interoperabilidad BIM ↔ ERP / NIIF)

### 8.1 El Reto de Interoperabilidad y la Solución por Doble Imputación
Mientras la obra (BIM + EDT + Presupuesto 5D) gestiona costos por **entregables físicos** (APUs compuestos por concreto, acero, mano de obra y equipo), la contabilidad colombiana bajo **PUC (Decreto 2650 adaptado a NIIF)** registra transacciones por **naturaleza del recurso** (facturas, nómina PILA, subcontratos).

Para resolver esta brecha sin contaminar el modelo IFC ni crear cientos de subcuentas contables ilegibles para la DIAN, se implementa un **Modelo de Llave Dual (Doble Imputación)**:
1. **Dimensión Técnica (`Centro_Costo_ERP`):** Cada Cuenta de Control de la EDT (`CC-01.1` a `CC-02.3`) se crea como un Centro de Costo exacto en el ERP (`PRY001-CC01.1` a `PRY001-CC02.3`).
2. **Dimensión Contable (`Cuenta_PUC`):** Cada transacción se imputa según la naturaleza del recurso en la **Clase 7 (Costos de Construcción)**.

### 8.2 Catálogo PUC Aplicable al Proyecto
* **`710505`** – Materia Prima: Concretos ($f'_c = 21\,\text{MPa}$ y $28\,\text{MPa}$).
* **`711005`** – Materia Prima: Acero de refuerzo y malla electrosoldada.
* **`720505`** – Mano de Obra Directa (cuadrillas, prestaciones y seguridad social PILA).
* **`730505`** – Costos Indirectos de Obra: Formaleta, equipos menores y bombeo.
* **`740505`** – Contratos de Servicios: Subcontratos especializados (excavación, compactación, impermeabilización).
* **`140505`** – Inventarios (Almacén de Obra): Recibe compras masivas y descarga al costo (`71xx`) solo mediante **Vale de Salida** con `Centro_Costo_ERP`, evitando distorsiones de falso sobrecosto en el $CPI$.
* **`233595`** – Costos y Gastos por Pagar (Provisiones de Obra): Registra avances físicos ejecutados cuya factura electrónica aún no se recibe al cierre semanal, evitando falsos ahorros en el $AC$.

### 8.3 Cierre Mensual según Tipo de Empresa (NIIF Colombia)
* **Contratista de Obra (NIIF 15):** Los saldos acumulados en la Clase 7 se trasladan al Costo de Ventas (**`613005`**) al reconocer ingresos por actas de obra ejecutada.
* **Promotor / Constructora Inmobiliaria:** Los saldos de la Clase 7 se capitalizan mensualmente al Activo en Obras en Construcción (**`141005`** Inventarios / **`150805`** Construcciones en Curso) hasta la escrituración o entrega final.

### 8.4 Entregables Contables Integrados en el Proyecto
* `tabla_puc_construccion.csv`: Catálogo PUC habilitado con reglas de afectación al `AC`.
* `tabla_apu_desglose_puc.csv`: Matriz puente que descompone los $\$7,934.46\,\text{USD}$ del presupuesto (`BAC`) por Cuenta de Control y Cuenta PUC.
* `tabla_auxiliar_contable_puc.csv`: Libro auxiliar contable simulado (Semanas 1 a 6) con facturas, nómina, vales de almacén y provisiones `233595` que alimentan automáticamente el **AC** del Dashboard EVM.
