# Caso 4 · Accidentes de tránsito en Yucatán (ATUS 2025, INEGI)

Evaluación Unit II — recolección, descripción, exploración y calidad de datos con Python.

## Contenido del repositorio
| Archivo | Descripción |
|---|---|
| `atus_yucatan_2025.ipynb` | Notebook con código, explicaciones y resultados (fuente, descripción, calidad, indicadores, P1–P6, verificación de cifras) |
| `data/atus_2025_yucatan.csv` | Microdatos ATUS 2025 filtrados a Yucatán (`EDO = 31`): 9,360 filas × 40 columnas. Idéntico al DBF oficial de INEGI filtrado |
| `presentation/Traffic_Accidents_in_Yucatan_2025.pptx` | Presentación de resultados (12 diapositivas, en inglés) |
| `presentation/guion_exposicion.md` | Guion de 10 minutos y decisiones por integrante |

## Cómo obtener los datos originales
1. Programa ATUS, INEGI: https://www.inegi.org.mx/programas/accidentes/
2. Descargar los microdatos de 2025 (`atus_2025.DBF`).
3. Diccionario de datos: https://www.inegi.org.mx/contenidos/programas/accidentes/microdatos/fd_bd_atus_2025.pdf
4. Filtrar `EDO == 31` (Yucatán) y guardar como CSV (ej. con `dbfread` + `pandas`).

- **Fecha de acceso:** 25/11/2026
- **Versión / corte:** ATUS 2025, microdatos anuales (año de referencia 2025)

## Cómo reproducir
```bash
pip install pandas numpy matplotlib scipy jupyter
jupyter notebook atus_yucatan_2025.ipynb   # Run All
```
La sección 9 del notebook compara cada cifra de la presentación contra el CSV y marca `REVISAR` si algo no coincide.

## Alcance y limitaciones
ATUS cubre zonas urbanas y suburbanas de jurisdicción no federal (no incluye carreteras federales) y registra muertos y heridos en el lugar del accidente. Los resultados son conteos, no tasas; 53 de 106 municipios no tienen registros.
