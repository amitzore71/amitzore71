<picture>
  <source media="(max-width: 740px)" srcset="https://raw.githubusercontent.com/amitzore71/amitzore71/main/assets/header-mobile.svg">
  <img width="100%" src="./assets/header.svg" alt="Amit Zore — Data &amp; AI Engineer in Mumbai, India">
</picture>

I build data pipelines and AI tools on **Google Cloud** and **AWS**. I’ve worked with BigQuery for over four years and delivered **4+ state-level education projects**, from attendance APIs to dashboards that track student progress.

**[LinkedIn](https://linkedin.com/in/amitzore/)** &nbsp; · &nbsp; [All repositories](https://github.com/amitzore71?tab=repositories)

## Selected projects

<table>
  <tr>
    <td align="center" width="62"><img src="./assets/query.svg" width="50" alt=""></td>
    <td>
      <strong><a href="https://github.com/amitzore71/bigquery-mcp-server">BigQuery MCP server</a></strong><br>
      <sub>Python · FastAPI · Gemini</sub><br>
      Gemini turns questions into SQL. I set a <a href="https://github.com/amitzore71/bigquery-mcp-server/blob/dc5083674ea0f5b05f466d67293b111386aad796/src/bqsaas/mcp/tools.py#L139-L176">default cap</a> of <strong>10&nbsp;GiB</strong> per query to keep large scans from running up the bill.
    </td>
  </tr>
  <tr>
    <td align="center" width="62"><img src="./assets/pipeline.svg" width="50" alt=""></td>
    <td>
      <strong><a href="https://github.com/amitzore71/CDC-ELT-Pipeline-with-Quality">Postgres to BigQuery</a></strong><br>
      <sub>Airflow · dbt · BigQuery</sub><br>
      Airflow picks up changes every <strong>5 minutes</strong>. If a <a href="https://github.com/amitzore71/CDC-ELT-Pipeline-with-Quality/blob/f29a30f7609b019388039d3ba117d957e6e7cd83/airflow/dags/dag_cdc_transform.py#L115-L154">quality check fails</a>, the batch stops and the alert includes a command to replay it.
    </td>
  </tr>
  <tr>
    <td align="center" width="62"><img src="./assets/events.svg" width="50" alt=""></td>
    <td>
      <strong><a href="https://github.com/amitzore71/databricks-real-time-clickstream">Clickstream analytics</a></strong><br>
      <sub>Databricks · PySpark</sub><br>
      PySpark <a href="https://github.com/amitzore71/databricks-real-time-clickstream/blob/6302eb2785e44bdcf629055e307418f16fc425c2/04_anomaly_detection.py#L21-L66">flags unusual changes</a> in purchases per page view using a <strong>14-day</strong> baseline for each device and channel.
    </td>
  </tr>
  <tr>
    <td align="center" width="62"><img src="./assets/parser.svg" width="50" alt=""></td>
    <td>
      <strong><a href="https://github.com/amitzore71/go-concurrent-log-parser">Concurrent log parser</a></strong><br>
      <sub>Go · Goroutines</sub><br>
      My Python script ran out of memory on a <strong>15&nbsp;GB</strong> log. I switched to Go so I could <a href="https://github.com/amitzore71/go-concurrent-log-parser/blob/0e2d0903a268615b89b385895989154495c48981/parser/parser.go#L10-L59">stream lines</a> to parallel workers.
    </td>
  </tr>
</table>

<details>
<summary><strong>Why did November’s login count change in December?</strong></summary>

A monthly report counted registered users who had signed in at least once. When I reran it in December, the November total had grown.

The query filtered registrations by date but read each user’s **current** login status. Someone who registered in November and first signed in on December 2 now counted toward November.

I tested a different rule. For people who registered in November, count only those whose **first check-in was before December 1**. December sign-ins could no longer change November’s total.

</details>
