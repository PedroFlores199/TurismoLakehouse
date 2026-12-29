# Informe Power BI

Abrir `Turismo.pbip` en una versión actual de Power BI Desktop para Windows. Autorizar acceso **anónimo** a `https://raw.githubusercontent.com`, actualizar las consultas y elegir año o provincia en los desplegables. Al abrirlo por primera vez aparece en blanco hasta pulsar **Actualizar ahora**. Los CSV son públicos y no contienen información personal.

## Páginas

1. Resumen: indicadores del año elegido, evolución mensual completa y distribución provincial.
2. Comparativa provincial: viajeros, noches, ocupación ponderada, variación y viviendas.
3. Mercados: gasto anual por país, peso de los cinco mercados sobre el total y gasto regional mensual, sin desglose provincial.
4. Previsión: último año observado, seis meses futuros y modelo por provincia. Los límites orientativos solo se muestran con una única provincia, porque su suma no es un intervalo conjunto.

Modelo: cinco tablas de hechos y tres dimensiones. `dim_year` filtra el calendario y el hecho anual; el calendario filtra los hechos mensuales y semestrales. Las relaciones provinciales solo llegan a hoteles, viviendas y previsiones. No se unen países a provincias.

La ocupación se pondera por plazas disponibles y días del mes. La estancia es la razón entre noches y viajeros. El interanual desplaza únicamente los meses observados. La cuota extranjera queda vacía si falta alguna observación. La medida de viviendas toma la última observación visible, sin sumar snapshots.

## Seguridad

Ocho roles fijos, uno por provincia. Filtran `dim_province` y, mediante sus relaciones, hoteles, viviendas y previsiones. Los hechos regionales se deniegan con `FALSE()` para esos roles; su acceso debe concederse por separado a usuarios regionales. Los roles no contienen usuarios ni correos.

En Desktop: **Modelado → Ver como** cada rol. Comprobar que solo aparece su provincia y que las visualizaciones regionales quedan vacías. En el servicio, asignar un único rol provincial a cada lector: varias pertenencias se combinan de forma aditiva. Los administradores del workspace no representan una prueba de RLS.

## Validación reproducible

```sh
dotnet run --project tools/ValidateSemanticModel -- powerbi/Turismo.SemanticModel/definition
uv run python tools/validate_pbir.py
```

TOM deserializa el modelo y comprueba sus dimensiones, relaciones, referencias y filtros. La validación PBIR utiliza copias de los esquemas oficiales, conservadas en `tools/pbir-schemas`. Son comprobaciones estructurales: no ejecutan DAX, no procesan el modelo ni certifican la representación visual.

## Comprobado en Power BI Desktop

El 29 de diciembre de 2026, en Power BI Desktop para Windows 11:

- El proyecto abre, actualiza las ocho tablas y dibuja las cuatro páginas sin errores.
- Las cifras de 2025 (viajeros, pernoctaciones, ocupación, variación y viviendas de las ocho provincias; gasto y cuota de mercados) coinciden con un cálculo independiente sobre los CSV.
- **Ver como** Granada: solo aparece su provincia y los datos regionales quedan vacíos. Los otros siete roles usan el mismo patrón y no se han probado uno a uno.

No se ha publicado en el servicio de Power BI. Las capturas de `docs/powerbi/` son del informe abierto en Desktop.

Documentación original: [PBIP](https://learn.microsoft.com/power-bi/developer/projects/projects-overview), [PBIR](https://learn.microsoft.com/power-bi/developer/projects/projects-report), [TMDL](https://learn.microsoft.com/analysis-services/tmdl/tmdl-overview).
