# TALLER 02 — Vigilancia estratégica con fuentes oficiales

## 1. Información sobre el evento práctico

### 1.1 Título del evento práctico
Construcción del análisis de contexto y tendencias del PETI mediante extracción, procesamiento y visualización de datos de fuentes estadísticas oficiales peruanas e internacionales.

### 1.2 Objetivos
- Identificar y consultar fuentes oficiales pertinentes al sector de la organización.
- Extraer series estadísticas reales de INEI, BCRP y Banco Mundial.
- Procesar y visualizar las series para sustentar el análisis de tendencias.
- Construir la matriz de vigilancia estratégica con trazabilidad de cada dato.
- Redactar la Sección 1.1 del PETI con afirmaciones referenciadas.
- Establecer un procedimiento de actualización de la vigilancia.

### 1.3 Tiempo de duración
**02 horas.**

### 1.4 Resultados de aprendizaje
- **RA1:** Aplica la dirección estratégica, definiendo la misión y visión.
- **RA2:** Desarrolla el análisis FODA.

### 1.5 Recursos
| Recurso | Para qué se usó |
| --- | --- |
| Google Colab | Entorno Python en la nube |
| Python | pandas, requests, matplotlib, openpyxl, reportlab |
| BCRP | API pública de series estadísticas |
| Banco Mundial | World Development Indicators API |
| INEI | ENAHO / indicadores TIC |
| Git | Trazabilidad y etiqueta v0.2 |

### 1.6 Seguridad
1. Se consumieron APIs y descargas públicas sin extracción automatizada masiva.
2. Cada serie conserva URL, fecha de descarga y hash para reproducibilidad.
3. Las transformaciones se documentan; la variación interanual del PBI se identifica como cálculo propio.
4. No se presenta como oficial ningún dato interno simulado del caso académico.

## 2. Procedimiento o metodología

### Paso A — Mapear las fuentes pertinentes al sector
Se definieron 9 fuerzas del contexto y se registró institución, indicador, URL,
periodicidad y última actualización en `VS01_fuentes.csv`.

### Paso B — Extraer series del BCRP mediante API
Se consumieron las series PN01207PM, PN01273PM y PN01770AM. Las respuestas se almacenaron
con URL de origen, fecha de descarga y hash. La variación interanual del PBI se calculó
de forma separada y se marcó como cálculo propio.

### Paso C — Extraer indicadores del Banco Mundial
Se consultaron cuatro indicadores para Perú, Chile, Colombia, México y Brasil. Se construyó
una comparación regional usando el último dato disponible de cada país.

### Paso D — Visualizar y construir la matriz de vigilancia
Se generó `VS_contexto.png` y una matriz de seis tendencias, tres oportunidades y tres amenazas.
Todas las filas contienen una decisión que obliga.

### Paso E — Redactar la Sección 1.1 del PETI
Se consolidó contexto general, oportunidades, amenazas, postura de TI, procedimiento de
actualización y fuentes consultadas en `1.1_contexto_tendencias.md`.

## 3. Resultados

| # | Resultado esperado | ¿Se logró? | Evidencia |
| --- | --- | --- | --- |
| 1 | Matriz de fuentes con al menos 7 fuerzas y fuente oficial | Sí | 01_marco/VS01_fuentes.csv |
| 2 | Series BCRP con URL, fecha y hash | Sí | evidencias/VS_series_bcrp.csv |
| 3 | Indicadores Banco Mundial con comparación regional | Sí | evidencias/VS_series_banco_mundial.csv |
| 4 | Al menos una serie de INEI/OSIPTEL/Datos Abiertos | Sí | evidencias/VS_serie_inei_tacna.csv |
| 5 | Gráfico de contexto con serie nacional y comparación regional | Sí | graficos/VS_contexto.png |
| 6 | Matriz de vigilancia con decisión que obliga | Sí | 01_marco/VS05_matriz_vigilancia.csv |
| 7 | Cero filas sin decisión asociada | Sí | Validación automática del notebook |
| 8 | Al menos 3 oportunidades y 3 amenazas con cifra y fuente | Sí | Matriz + sección 1.1 |
| 9 | Postura de TI identificada y justificada | Sí | Sección 1.1.4 |
| 10 | Procedimiento de actualización con responsable y umbral | Sí | Sección 1.1.5 |
| 11 | Sección 1.1 redactada con fuentes | Sí | 01_marco/1.1_contexto_tendencias.md |
| 12 | Etiqueta v0.2 y hashes registrados | Sí | .git tag v0.2 + evidencias/HASHES.txt |

## 4. Conclusiones

1. La vigilancia estratégica se convierte en insumo del PETI cuando una cifra oficial se vincula con un efecto organizacional y una decisión concreta; por ello todas las filas de la matriz contienen una decisión que obliga.
2. El acceso a Internet en Tacna aumenta 1.0 puntos porcentuales entre 2011 y 2024; esto respalda ampliar servicios digitales, aunque la brecha residual exige conservar alternativas híbridas.
3. La exposición del portafolio TI a moneda extranjera vuelve material el riesgo cambiario: el caso supone 65% de contratos en US$ y la serie BCRP muestra un rango de 12.6% en las últimas observaciones.
4. La comparación regional evita asumir que una tendencia global se manifiesta con la misma intensidad en todos los países; los indicadores homogéneos del Banco Mundial permiten contextualizar la posición de Perú.

## 5. Cuestionario

**1. Diferencia estrategia de dirección estratégica e indica en qué momento del proceso se ubica la formulación de un PETI.**

La estrategia define elecciones y renuncias para alcanzar una posición; la dirección estratégica es el proceso continuo de análisis, formulación, implementación y control. La formulación del PETI se ubica después del diagnóstico y antes de la ejecución, porque traduce prioridades institucionales en objetivos, capacidades, iniciativas, riesgos y recursos de TI.

**2. ¿Por qué una estrategia que no renuncia a nada no es una estrategia? Ilustra con una decisión concreta.**

Porque los recursos son limitados y una estrategia exige priorizar. En SEAS se priorizan autoservicio digital y campus virtual, por lo que se posterga la renovación estética de sistemas administrativos que no afecten continuidad, seguridad ni experiencia del estudiante.

**3. Identifica la postura de TI con dos evidencias y explica su implicancia.**

La postura es Giro estratégico. El caso simulado establece que 68% de los procesos críticos depende directamente de TI. Actualmente 42% de los servicios al estudiante es digital y la meta es 75% en 24 meses. Esto implica que TI debe crear capacidades que habiliten nuevos canales, modelos híbridos y escalabilidad; el PETI debe incluir arquitectura, datos, seguridad, continuidad y portafolio digital.

**4. La serie del BCRP muestra una depreciación del __ % en 24 meses. ¿Qué decisión obliga si 60% del presupuesto TI está en dólares?**

Con las últimas 24 observaciones, la variación inicio-fin es -9.1% y el rango mínimo-máximo 12.6%. Si 60% del presupuesto TI estuviera en dólares, se debe incorporar reserva cambiaria, renegociar cláusulas de precio y revisar contratos plurianuales o alternativas en soles.

**5. Explica por qué debe registrarse URL, fecha de descarga y hash.**

La URL identifica la fuente primaria; la fecha fija la versión temporal; y el hash demuestra integridad del archivo. En conjunto hacen reproducible y auditable el análisis.

**6. Una tendencia relevante no tiene serie estadística disponible. ¿La incluye en el plan?**

No debe incorporarse como tendencia cuantificada ni indicador formal hasta contar con evidencia reproducible. Puede mantenerse como hipótesis o riesgo cualitativo separado con un mecanismo de monitoreo y un indicador proxy.

**7. Redacta el umbral de alerta de una de sus series.**

Tipo de cambio BCRP: si la variación acumulada supera 8% en 12 meses, TI y Finanzas revisarán contratos en dólares, reserva presupuestal y prioridades del portafolio antes de la revisión anual.

## 6. Referencias bibliográficas

- Rodríguez Bermúdez, J. R. (2015). *Planificación y dirección estratégica de sistemas de información*. Editorial UOC.
- Rodríguez Bermúdez, J. R. (2015). *Usos estratégicos de las TIC*. Editorial UOC.
- González Millán, J. (2020). *Manual práctico de planeación estratégica*. Ediciones Díaz de Santos.
- Porter, M. E. (1996). What is strategy? *Harvard Business Review*, 74(6), 61–78.
- Instituto Nacional de Estadística e Informática. *Encuesta Nacional de Hogares / Estadísticas TIC*.
- Banco Central de Reserva del Perú. *Series estadísticas*.
- Banco Mundial. *World Development Indicators*.
- OSIPTEL. *Indicadores del mercado de telecomunicaciones*.
- Ministerio de Economía y Finanzas. *Consulta Amigable*.
- Decreto Supremo 085-2023-PCM, Política Nacional de Transformación Digital al 2030.
- ISO/IEC 42001:2023. *Artificial intelligence — Management system*.

## 7. Anexos

- `anexo_A_matriz_vigilancia.xlsx`
- `anexo_B_series_descargadas.zip`
- `anexo_C_graficos_contexto.png`
- `anexo_D_seccion_1_1.pdf`

# Producto complementario del PETI

## 1.1 Contexto y tendencias

### 1.1.1 Contexto general

Servicios Educativos Andinos del Sur S.A.C. (SEAS) es una organización simulada del sector Educación y capacitación profesional privada ubicada en
Tacna, Perú. Su estrategia de crecimiento depende del acceso digital de estudiantes,
la disponibilidad de canales móviles y la sostenibilidad financiera del portafolio de TI.

La vigilancia integra series del BCRP, Banco Mundial e INEI. El último tipo de cambio analizado es
S/ 3.400 por US$, mientras que la inflación interanual de la serie usada es 4.1%.
En Tacna, el indicador INEI de hogares con acceso a Internet alcanza 27.0% en 2024.
En Banco Mundial, el uso de Internet en Perú alcanza 82.0% en 2024.

### 1.1.2 Tendencias que representan oportunidad

| Fuerza | Evidencia (dato con cifra) | Fuente y año | Efecto sobre la organización | Decisión que obliga | Horizonte |
| --- | --- | --- | --- | --- | --- |
| Conectividad digital en Tacna | En Tacna, los hogares con acceso a Internet alcanzan 27.0% en 2024, frente a 26.0% en 2011 (+1.0 p.p.). | INEI - ENAHO, 2024 | Amplía la base potencial de estudiantes para matrícula, aulas virtuales, pagos y atención remota. | Priorizar autoservicio digital y elevar servicios digitalizados de 42% a 75% en 24 meses. | 12–24 meses |
| Uso de Internet en Perú | En Perú, el uso de Internet alcanza 82.0% de la población en 2024, con una variación aproximada de 22.0 p.p. frente al dato de referencia. | Banco Mundial, 2024 | Mejora la viabilidad de educación híbrida y captación digital fuera de Tacna. | Diseñar una arquitectura de campus virtual escalable y un canal de admisión 100% digital. | 12–36 meses |
| Alta disponibilidad de acceso móvil | Perú registra 124.6 suscripciones móviles por cada 100 personas en 2024. | Banco Mundial, 2024 | El teléfono móvil puede ser canal primario de notificaciones, microcontenidos y autenticación. | Adoptar diseño mobile-first y servicios compatibles con conectividad móvil. | 12–24 meses |

### 1.1.3 Tendencias que representan amenaza

| Fuerza | Evidencia (dato con cifra) | Fuente y año | Efecto sobre la organización | Decisión que obliga | Horizonte |
| --- | --- | --- | --- | --- | --- |
| Volatilidad cambiaria | El tipo de cambio presenta un rango de variación de 12.6% en las últimas 24 observaciones; la variación inicio-fin es -9.1%. | BCRP, Jul.2026 | El 65% de licencias y contratos TI del caso está denominado en US$. | Incorporar bandas de contingencia cambiaria, cláusulas de reajuste y evaluación multianual de contratos en dólares. | Continuo |
| Inflación | La inflación interanual del último dato BCRP es 4.1%. | BCRP, Jul.2026 | Presiona costos de soporte, equipamiento, servicios tercerizados y renovación de infraestructura. | Revisar trimestralmente el TCO del portafolio TI y activar repriorización al superar el umbral. | 12 meses |
| Brecha residual de conectividad en Tacna | Aun con el avance observado, la brecha respecto a cobertura total equivale a 73.0 puntos porcentuales en el último dato INEI de Tacna (2024). | INEI - ENAHO, 2024 | Una estrategia exclusivamente digital puede excluir a estudiantes con conectividad limitada. | Mantener rutas híbridas de atención y materiales de bajo consumo de datos hasta cumplir el umbral de acceso. | 12–24 meses |

### 1.1.4 Posición de TI en la organización

La postura de TI se clasifica como **Giro estratégico**.

- Evidencia interna simulada 1: El caso simulado establece que 68% de los procesos críticos depende directamente de TI.
- Evidencia interna simulada 2: Actualmente 42% de los servicios al estudiante es digital y la meta es 75% en 24 meses.

**Implicancia:** TI debe crear capacidades que habiliten nuevos canales, modelos híbridos y escalabilidad; el PETI debe incluir arquitectura, datos, seguridad, continuidad y portafolio digital.

### 1.1.5 Procedimiento de actualización de la vigilancia

| Serie | Frecuencia | Responsable | Umbral de alerta | Acción |
| --- | --- | --- | --- | --- |
| Tipo de cambio interbancario BCRP | Mensual | Jefatura de TI + Finanzas | Variación acumulada > 8% en 12 meses | Revisar contratos en US$, contingencia y presupuesto |
| Inflación interanual BCRP | Mensual | Finanzas | Inflación > 4% | Reestimar TCO y repriorizar inversiones no críticas |
| Hogares con Internet en Tacna - INEI | Trimestral/anual según publicación | Planeamiento + TI | Acceso < 65% o retroceso anual > 2 p.p. | Mantener/reforzar rutas híbridas |
| Uso de Internet - Banco Mundial | Anual | Planeamiento | Brecha de Perú frente al líder regional > 10 p.p. | Revisar supuestos de expansión digital |
| Suscripciones móviles - Banco Mundial | Anual | TI + Experiencia del estudiante | Caída > 5% interanual | Reevaluar estrategia mobile-first |

Si un umbral se activa, TI documentará el cambio, evaluará impacto sobre objetivos, riesgos y presupuesto
y elevará una recomendación de revisión extraordinaria del PETI antes del ciclo anual.

### 1.1.6 Fuentes consultadas

| Institución | Publicación/Recurso | Año/periodo | URL |
| --- | --- | --- | --- |
| BCRP | Series estadísticas | Jul.2026 | https://estadisticas.bcrp.gob.pe/estadisticas/series/api/PN01207PM/json/2020-1/2026-8/esp |
| Banco Mundial | World Development Indicators | 2024 | https://api.worldbank.org/v2/country/PER;CHL;COL;MEX;BRA/indicator/IT.NET.USER.ZS?format=json&date=2016:2026&per_page=500 |
| INEI | Hogares que acceden al servicio de Internet / ENAHO | 2024 | https://www.inei.gob.pe/media/MenuRecursivo/indices_tematicos/c17_1_1.xlsx |