# Integración BIM – Control de Obra (EIR + BEP + LOIN + EDT + 4D/5D + PUC Colombia + EVM)

Proyecto tipo educativo e interactivo (enfoque agnóstico de software con estándares abiertos) que demuestra cómo integrar el **Modelo 3D (IFC4)**, la **EDT**, el **Presupuesto (5D)**, el **Cronograma (4D)**, la **Contabilidad Colombiana (PUC / NIIF)** y el **Seguimiento por Valor Ganado (EVM)** para un pórtico en concreto reforzado de 5.0 × 5.0 m.

![Flujo de Integración de Proyectos de Construcción](flujo_integracion_bim_puc.jpg)

---

## Cómo abrir la plataforma interactiva

* **En línea (GitHub Pages):** Una vez activado GitHub Pages en *Settings → Pages → Branch: `main`*, cualquier estudiante puede abrir directamente la aplicación en el navegador sin instalar nada.
* **Local:** Descargue o clone el repositorio y abra [`index.html`](index.html) en Chrome, Edge, Safari o Firefox.

---

## Contenido de la Plataforma (`index.html`)

| Pestaña | Contenido |
| :--- | :--- |
| **0. Ruta de Integración** | Mapa visual paso a paso (imagen proyectable a pantalla completa), 8 pasos metodológicos y 4 reglas de validación para proyectos tipo de estudiantes. |
| **1. Marco BIM & PUC** | Fundamentos contractuales (EIR, BEP, LOIN), arquitectura de **Doble Imputación** (`Centro_Costo_ERP` × `Cuenta_PUC`), mapeo multifacético **OmniClass (ISO 12006-2) ↔ PUC** y cierre mensual NIIF (Contratista `613005` vs. Promotor `141005`/`150805`). |
| **2. Modelo 3D & Relación** | Visor 3D interactivo (Three.js) con 24 elementos sin traslapes; al hacer clic en cualquier pieza se muestra su relación con EDT, Presupuesto 5D, Cronograma 4D, Centro de Costo ERP y desglose por Cuenta PUC. |
| **3. Tablas (4D / 5D / PUC)** | Tablas independientes relacionadas (EDT, Presupuesto 5D, Cronograma 4D, Catálogo PUC, Matriz Puente APU ↔ PUC y Matriz LOIN). |
| **4. Simulación 4D/5D** | Simulación constructiva animada **día a día (0–36)** y **semana a semana (0–6)** con visor 3D progresivo, bitácora diaria, Gantt 4D y todas las tablas actualizándose en vivo. |
| **5. Control EVM & PUC (Extra)** | Simulador de cortes semanales con Curva S (`PV`, `EV`, `AC`), gráfico de sobrecostos por cuenta PUC y Libro Auxiliar Contable filtrable, más selector de moneda **USD / COP**. |

---

## Estructura de Archivos del Repositorio

* **`index.html`** — Aplicación web interactiva completa (tema claro).
* **`flujo_integracion_bim_puc.jpg`** — Infografía del flujo de procesos paso a paso (16:9).
* **`Portico_EVM_LOIN.ifc`** — Modelo 3D abierto en formato IFC4 (24 elementos sin traslapes, `IfcClassificationReference` OmniClass y `Pset_ControlObra_EVM` con `Centro_Costo_ERP`).
* **`especificaci_n_loin_y_arquitectura_de_control_evm.md`** — Documento maestro de especificación técnica (EIR, BEP, LOIN, EVM y PUC).
* **Tablas de Datos Independientes (CSV UTF-8):**
  * `tabla_sistema_clasificacion_omniclass.csv` — Clasificación multifacética OmniClass (Tabla 21 + Tablas de Recursos 22, 23, 34, 35, 41).
  * `tabla_edt.csv` — Estructura de Desglose del Trabajo (EDT / Cuentas de Control).
  * `tabla_presupuesto.csv` — Presupuesto Línea Base 5D (`BAC = $7,934.46 USD`).
  * `tabla_cronograma.csv` — Cronograma Línea Base 4D (6 semanas / 36 días).
  * `tabla_puc_construccion.csv` — Catálogo PUC Colombia para construcción (Clase 7, Almacén `140505`, Provisiones `233595` y cierres NIIF).
  * `tabla_apu_desglose_puc.csv` — Matriz puente de descomposición APU ↔ PUC (cuadre exacto `$7,934.46 USD`).
  * `tabla_auxiliar_contable_puc.csv` — Libro Auxiliar Contable simulado (Semanas 1 a 6) que alimenta el `AC` del EVM.
