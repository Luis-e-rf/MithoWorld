<h1 align="center">MithoWorld</h1>

<p align="center"><strong>Ingeniería de datos y aprendizaje automático en una arena de criaturas</strong></p>

Simulé 10 000 duelos entre 50 criaturas para estudiar qué combinaciones ganan con más frecuencia. Con esos resultados construí un panel de análisis en PostgreSQL y entrené al Oráculo, el modelo que pronostica el ganador cuando eliges dos rivales en la Arena.

<p align="center"><a href="https://mithoworld.yurack.com/arena/"><strong>Probar un duelo en la Arena →</strong></a> &nbsp; · &nbsp; <a href="https://mithoworld.yurack.com/analytics/">Abrir Analytics</a> &nbsp; · &nbsp; <a href="https://mithoworld.yurack.com/">Visitar la Galería</a></p>

## Dos preguntas sobre el mismo universo

<table>
  <thead>
    <tr>
      <th width="50%" align="left">¿Qué elemento gana con más frecuencia?</th>
      <th width="50%" align="left">¿Quién ganaría este duelo?</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td valign="top">
        <a href="static/img/analytics.png"><img src="static/img/analytics.png" alt="Analytics compara la presencia de cada elemento en el catálogo con su porcentaje de victorias"></a>
        <p><strong>Fuego gana el 69,6 %</strong> de sus cruces contra otros tipos primarios. Son 1 704 victorias en 2 448 encuentros, con solo 7 criaturas de Fuego en un catálogo de 50.</p>
        <a href="apps/analytics/sql/dashboard_universo.sql">Ver cómo se calcula en SQL</a>
      </td>
      <td valign="top">
        <a href="static/img/arena-combate.png"><img src="static/img/arena-combate.png" alt="La Arena compara a Jynx y Vorlag y muestra el pronóstico y la crónica"></a>
        <p><strong>Vorlag parte como favorito.</strong> Jynx lo supera por 65 puntos en velocidad, pero Vorlag tiene más ataque, defensa y salud. El Oráculo le da un 93,7 % de confianza.</p>
        <a href="https://mithoworld.yurack.com/arena/">Elegir otra pareja</a>
      </td>
    </tr>
  </tbody>
</table>

<details>
<summary><strong>Ver el catálogo que alimenta ambas vistas</strong></summary>

<p>Cada criatura tiene cuatro estadísticas y hasta dos tipos elementales. Abre su ficha para consultar su puesto en el universo y su historial frente a cada rival.</p>

<p align="center"><a href="static/img/home-v2.png"><img src="static/img/home-v2.png" width="560" alt="Kaelith, Zyrion y Morvath en la Galería, con sus retratos, tipos y estadísticas"></a></p>

</details>

## Del dato al pronóstico

- **Carga idempotente.** Cada fila representa un combate. El cargador verifica las huellas SHA-256 del archivo y del catálogo antes de escribir en PostgreSQL. Puedes repetir la carga del lote sin duplicar duelos. [Carga y validación del lote](apps/analytics/management/commands/cargar_combates_simulados.py)
- **Ranking y muestra mínima.** Las funciones de ventana de SQL sitúan a cada criatura en el ranking global y comparan sus estadísticas con la media de su elemento. Para destacar a un rival favorable o a una némesis se requieren ocho enfrentamientos entre ambos. [Ranking y medias](apps/analytics/sql/perfil_criatura.sql) · [Historial por rival](apps/analytics/sql/matchups_criatura.sql)
- **Evaluación por pareja.** Para evaluar el Random Forest de scikit-learn se reservaron 1 983 duelos. Cada pareja y sus revanchas quedaron en el mismo grupo, de modo que el modelo se evaluó con combinaciones que nunca vio al entrenar. El modelo anticipó correctamente el resultado del simulador en el **85,17 %** de los duelos reservados. [Resultados de evaluación](apps/ml/ml_models/modelo_metadata.json)

## Arquitectura de la demo

Cloudflare Tunnel conecta el navegador con Django en Google Cloud. La Arena guarda el pronóstico y lo muestra al visitante. Si pides la crónica, un proceso en segundo plano consulta a OpenRouter y valida el relato contra los datos guardados del combate.

```mermaid
flowchart TD
    visita["Visitante"] -->|HTTPS| cf["Cloudflare"]
    cf -->|Cloudflare Tunnel| web
    lote["Lote de duelos simulados"] -->|Entrenamiento| modelo
    lote -->|Carga de resultados| db

    subgraph gcp["Google Cloud · Compute Engine"]
        web["MithoWorld · Django"]
        modelo["Oráculo · Random Forest"]
        db[("PostgreSQL")]
        cronista["Cronista"]
        web -->|Predicción en la Arena| modelo
        web -->|Catálogo, historial y análisis SQL| db
        db -->|Crónicas en cola| cronista
    end

    cronista -->|Generación del relato| llm["OpenRouter"]
```

[Arquitectura de los cuatro dominios](ARCHITECTURE.md) · [Ejecutar el proyecto en local](docs/operacion.md) · [Decisiones y pruebas](IMPLEMENTATION_PHASES.md)

**Luis Ernesto Rodríguez Felacio** · Ingeniero Informático y Especialista en Inteligencia Artificial. [LinkedIn](https://www.linkedin.com/in/luis-ernesto-rodriguez-felacio/)
