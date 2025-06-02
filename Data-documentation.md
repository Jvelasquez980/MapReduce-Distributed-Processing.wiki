# Data Dictionary: Colombian Departmental GDP Dataset

This document describes the structure, content, and semantics of the dataset used in this project: Department-level GDP data by sector in Colombia, sourced from [datos.gov.co](https://www.datos.gov.co/).

---

##  Dataset Overview

- **Source**: [datos.gov.co](https://www.datos.gov.co/resource/kgyi-qc7j.json)  
- **API Endpoint**: `https://www.datos.gov.co/resource/kgyi-qc7j.json`  
- **Format**: CSV (Comma-Separated Values)  
- **Temporal Coverage**: 2005 to 2023  
- **Unit**: Billions of Colombian Pesos (COP)

---

## Columns and Descriptions

| Column Name                     | Type    | Description                                                                 |
|--------------------------------|---------|-----------------------------------------------------------------------------|
| `a_o`                          | `int`   | Year of observation (e.g., `2020`)                                          |
| `actividad`                    | `string`| Specific economic activity (e.g., `"Construcción"`)                         |
| `sector`                       | `string`| Broad economic sector: `Agropecuario`, `Industria`, or `Servicios`         |
| `tipo_de_precios`             | `string`| Price type: current (`"corrientes"`) or constant (`"constantes"`)          |
| `c_digo_departamento_divipola`| `string`| Unique numeric DIVIPOLA code of the department                             |
| `departamento`                | `string`| Name of the department (e.g., `"Antioquia"`, `"Cundinamarca"`)             |
| `valor_miles_de_millones_de`  | `float` | GDP value in billions of COP (thousands of millions of pesos)              |

---

##  Sample Row

```
a_o,actividad,sector,tipo_de_precios,c_digo_departamento_divipola,departamento,valor_miles_de_millones_de  
2020,Construcción,Industria,Constantes,05,Antioquia,123.45
```

---

##  Key Notes

- `valor_miles_de_millones_de` represents GDP in **billions of COP**.
- Department names may include UTF-8 characters (e.g., `Bogotá D.C.`, `Atlántico`).
- `tipo_de_precios` is critical for distinguishing **nominal** vs. **inflation-adjusted** (real) values.

---

##  Recommended Filters

- Use only `tipo_de_precios == "Constantes"` for inflation-adjusted analysis.
- Aggregate by `a_o` and `departamento` to get annual GDP per department.
- Aggregate by `sector` to evaluate economic structure and shifts across time.

---

