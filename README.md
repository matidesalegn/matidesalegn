# Matiwos Desalegn

I'm a senior data engineer in Addis Ababa. I design and build governed data platforms for fintech and digital lending, from source systems and change data capture (CDC) to tested models and dashboards. I've worked with data and software since 2021, and on production data platforms since 2024. AI engineering is my second discipline.

My production career is in fintech. In projects of my own I bring the same way of working to [health](https://matidata.ethioneural.com/health) and to [climate and agriculture](https://matidata.ethioneural.com/climate-agriculture): patient records, survey data, weather records, satellite images and maps, and a final-year project that recognised cotton leaf diseases from photos.

I'm open to Senior Data Engineer, Data Platform Engineer, Data Architect, Analytics/BI and AI Engineer roles: remote, in Addis Ababa, or relocating for the right one. I also take on selected consulting in data and AI.

[Portfolio](https://matidata.ethioneural.com) | [CV](https://matidata.ethioneural.com/cv) | [Evidence](https://matidata.ethioneural.com/evidence) | [LinkedIn](https://www.linkedin.com/in/matiwos-desalegn/) | [Book a call](https://cal.com/matiwos-desalegn-b2fps4/matidata)

## Projects to start with

**Data platforms**

- [Streaming with SLOs](https://github.com/matidesalegn/wikimedia-streaming-slos): Kafka, Flink SQL and ClickHouse, with alerts on freshness and completeness. In a forced outage on synthetic events, 19,263 events came through with none lost and none counted twice.
- [Chicago bike share in Power BI](https://github.com/matidesalegn/powerbi-divvy-mobility): a model and report on 11.5 million trips, kept as code. All 26 DAX tests match answers worked out separately in DuckDB.
- [CDC Starter](https://github.com/matidesalegn/cdc-starter): PostgreSQL to ClickHouse with Debezium, Redpanda and dbt in one command, with checks that the warehouse matches the source.

**Health**

- [Snowflake health data vault](https://github.com/matidesalegn/snowflake-health-data-vault): synthetic patient records modelled with dbt as a Data Vault, with health information masked by role. All 139 build steps pass, 89 of them tests.
- [Monitoring and evaluation pipeline](https://github.com/matidesalegn/odk-kobo-merl-pipeline): ODK survey records taken through quality checks and indicators to an evaluation and a quarterly report. The data is synthetic, and the evaluation estimated 8.4 points where 8.0 had been planted.
- [East Africa health access](https://github.com/matidesalegn/east-africa-health-access): Spark, Sedona and H3 measuring how far 314 million people in nine countries live from the nearest mapped health facility.

**Climate and agriculture**

- [Garissa flood radar](https://github.com/matidesalegn/garissa-flood-radar): the April to May 2024 flood on Kenya's Tana River mapped from free radar and optical satellite images, with 3,633 hectares of cropland under water. The radar was right 87% of the time against a second satellite and found 48% of the flood it saw. Against the UN's own map of 5 May it was right 91% of the time and found half of the water.
- [Databricks climate lakehouse](https://github.com/matidesalegn/databricks-climate-lakehouse): 46.3 million weather records from stations across Africa, from raw files to a governed table and a rainfall forecast, deployed as one bundle.
- [Hourly weather on Hadoop](https://github.com/matidesalegn/noaa-isd-hadoop-spark): 148 million observations from stations worldwide, with small files packed first and Spark and MapReduce measured on the same input.

More: a larger CDC pipeline on [World Bank data](https://github.com/matidesalegn/wb-cdc-analytics), with Airflow, Prometheus and alert runbooks.

These are my own projects, on public or synthetic data. My production work is in private employer repositories, and the [CV](https://matidata.ethioneural.com/cv) covers it.

## Tools

- **In production:** Apache Iceberg, Apache Polaris, Trino, Amazon Redshift, ClickHouse, Aurora PostgreSQL, dbt, Apache Airflow, OLake, Apache Superset, AWS, Google Cloud (BigQuery, Cloud Storage, Firebase, Google Analytics), Kubernetes, GitLab CI, Terraform, Snowflake, Databricks, Apache Spark, Polars, DuckDB, Apache Kafka, Debezium, Prometheus, Grafana, Python and SQL.
- **In my own projects:** Apache Flink, Redpanda, Apache Hadoop, Power BI, ODK Central, Apache Sedona, H3, STAC, xarray and Zarr.
- **For AI work:** Feast, LangChain, Hugging Face and Ollama, and a [text-to-SQL-to-visualization tool](https://matidata.ethioneural.com/architecture#text-to-sql) that answers business teams' plain-English questions with charts, in production, on Gemini Flash and Llama served by Groq.
- **For BI work:** [Kimball star schemas](https://matidata.ethioneural.com/architecture#star-schemas) with SCD Type 2 history, [KPI definitions](https://matidata.ethioneural.com/architecture#kpi-definitions) agreed with business leaders, and churn, customer lifetime value and growth analytics, in production.

## Writing and research

- [How small, how quantized?](https://matidata.ethioneural.com/work/amharic-slm-quantization) A study of small language models for Amharic, published as an EthioNeural preprint ([DOI](https://doi.org/10.5281/zenodo.25717176), [code](https://github.com/ethioneural/amharic-slm-quantization)).
- [CDC that tells the truth](https://matidata.ethioneural.com/writing/cdc-that-tells-the-truth), with earlier writing on [Medium](https://medium.com/@mathiwossilvio).
- [Free checklists and guides](https://matidata.ethioneural.com/resources) for CDC pipelines, platform choices and AI readiness, plus [talks and workshops](https://matidata.ethioneural.com/talks), [how I use AI](https://matidata.ethioneural.com/ai) and [ways to work together](https://matidata.ethioneural.com/services#where-to-start).
- [EthioNeural](https://ethioneural.com/), my work on AI for Ethiopian languages.

## Contact

[mathiwossilvio@gmail.com](mailto:mathiwossilvio@gmail.com), Telegram [@matidata](https://t.me/matidata), [WhatsApp](https://wa.me/251960628000), or the [contact page](https://matidata.ethioneural.com/contact).

For AI assistants, a plain-text profile: [llms.txt](https://matidata.ethioneural.com/llms.txt) and [llms-full.txt](https://matidata.ethioneural.com/llms-full.txt).
