# Bogotá DataJam 2026 - Entrega Final
## Proyecto: Disparidad Territorial en la Infraestructura Verde y Determinantes Socioambientales en Bogotá, D.C.
**Equipo:** Neodatos Bogotá  
**Integrantes:**
- Mauricio Alejandro Velásquez Pulido (Analista de datos) - mavelasquezp@udistrital.edu.co
- Cristian Mendivelso Forigua (Analista de políticas públicas)
- Claudia Patricia Ruiz Sierra (Experto temático)  
**Institución:** Universidad Distrital Francisco José de Caldas  

---

## 1. Descripción del Problema Abordado
En Bogotá D.C. existe una distribución inequitativa del espacio público verde y del arbolado urbano. Las localidades con menor cobertura vegetal experimentan mayores presiones térmicas (islas de calor) y concentración de contaminantes (PM10 y PM2.5), lo que exacerba los factores de estrés ambiental, afectando la salud física, el descanso y el bienestar psicosocial de las comunidades urbanas.

---

## 2. Estructura del Repositorio
├── data/                  # Datasets tabulares e instrucciones de fuentes abiertas
├── notebooks/             # Scripts y Notebooks de limpieza, integración y análisis espacial
├── outputs/               # Visualizaciones exportadas y reporte PDF
├── docs/                  # Formulario de caracterización y Nota Técnica
└── README.md              # Documentación general del repositorio

---

## 3. Fuentes de Datos Utilizadas
1. **SigAU - Censo del Arbolado Urbano de Bogotá:** Jardín Botánico de Bogotá (JBB) - Portal de Datos Abiertos de Bogotá.
2. **Cobertura de Espacio Público por Habitante / Inventario de Parques:** Defensoría del Espacio Público (DADEP).
3. **Divipola - Delimitación Territorial por Localidades:** Secretaría Distrital de Planeación (SDP).
4. **Observatorio de Salud y Ruido en Adultos:** Saludata / Secretaría Distrital de Salud.

---

## 4. Metodología General del Análisis
1. **Limpieza y Estandarización:** Procesamiento de registros nulos y ajuste de tipos de datos en Python/R.
2. **Integración Territorial:** Agregación de datos de arbolado, calidad del aire y salud auditiva/estrés utilizando la `Localidad` como unidad espacial estándar.
3. **Análisis Multivariable:** Evaluación de la correlación entre déficit verde, presiones ambientales (Temperatura, PM10, PM2.5) e indicadores de afectación a la salud (alteraciones del sueño y estrés).
4. **Visualización Interactiva:** Desarrollo de un Dashboard en Looker Studio organizado en 5 vistas analíticas.

---

## 5. Instrucciones para Ejecutar el Código
1. Clonar el repositorio:
   ```bash
   git clone [https://github.com/mauricioalejandrovelasquez2003-arch/datajam-bogota-neodatos.git](https://github.com/mauricioalejandrovelasquez2003-arch/datajam-bogota-neodatos.git)
   cd datajam-bogota-neodatos
