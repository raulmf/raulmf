![Raúl Martínez Fernández · Solution Engineering Manager @ Esri Spain • Technology Consulting • Enterprise Architecture • AI & Digital Transformation • Agentic AI • Spatial Digital Twins • PMP®](https://raw.githubusercontent.com/raulmf/raulmf/eb9a54682e41894ef435fba18a38dc5c371adc01/harbor.svg)

[LinkedIn](https://www.linkedin.com/in/raul-martinez-fernandez-72358239/) · [Public repositories](https://github.com/raulmf?tab=repositories&type=public)

I am a technology consultant and solution engineer with more than 25 years of experience spanning enterprise architecture, software engineering, digital transformation and international project delivery.

At Esri Spain, I lead a team of senior solution engineers, helping organizations translate complex business challenges into technology strategies, enterprise architectures and actionable solutions.

Earlier in my career, I combined hands-on software development with leading international technology consulting projects across Europe, the Americas and the Middle East. Today, I leverage that engineering background and agentic AI to accelerate prototyping, validate architectural decisions and demonstrate the potential of emerging technologies.

My current interests include agentic AI, enterprise AI architecture, multi-agent systems and modern data platforms, with a focus on automating complex workflows and integrating AI agents into enterprise systems.

## Applied AI and Location Intelligence

**[Agentic AI for Geospatial Workflows](https://github.com/raulmf/agentic-ai-geospatial-workflows)**  
I built a street-cleaning assistant to measure municipal service performance. It reconstructs vehicle routes from historical GPS records and applies a specified cleaning width to each route. It then intersects the resulting swaths with street boundaries from Madrid’s Geoportal, the municipality’s authoritative source for geospatial data, to estimate the percentage of each street’s surface cleaned. The application loads GPS data into DuckDB and uses its spatial functions in SQL to analyze vehicle routes.

Moreover, if someone reports that a cleaning truck hit a parked car, municipal staff can check whether GPS records place a truck near the reported location at the given date and time. Those records can help narrow the investigation, but they cannot establish whether a collision occurred.

For the second prototype, I downloaded a full year of citizen complaints and incident reports from the City of Madrid’s open data portal and loaded them into Google BigQuery as a spatial data warehouse. Municipal staff can ask questions such as “Which areas had recurring complaints?” The agent selects a query, runs it against BigQuery and maps the results.

Both public demos use synthetic data and rule-based planning so they can run offline without consuming LLM tokens.

**[HERMES — Retrieval-Augmented Generation (RAG)](https://github.com/raulmf/hermes-transport-rag)**  
HERMES is a public mapping platform from Spain’s Ministry of Transport and Sustainable Mobility. It brings together data on roads, railways, ports and airports. I’m testing whether analysts can ask in Spanish who owns the railway segment between Olloniego and Ablaña without knowing which map layer or field to search.

I built a local retrieval-augmented generation (RAG) prototype using 1,182 railway records from HERMES. Python matches station pairs directly and uses FAISS for semantic search when needed. The prototype asks a local language model running through Ollama to cite the records behind each answer so analysts can check the result.

## Integration and Analytics

**[Connecting enterprise data to ArcGIS](https://github.com/raulmf/arcgis-custom-data-feeds-public)**  
These JavaScript providers let map applications query Databricks, DuckDB, Parquet and FIWARE through ArcGIS Enterprise feature services. At the 2025 Esri Spain User Conference, I demonstrated four DuckDB connectors for taxi trip data stored in Parquet.

[Watch the demo from 2:50](https://www.youtube.com/watch?v=kHJsFQVx1eo&t=170s) · [Explore the four connectors](https://github.com/raulmf/arcgis-custom-data-feeds-public#duckdb-demo-at-the-2025-esri-spain-user-conference)

**[Tracking vessel traffic in Flensburg](https://github.com/raulmf/ais-vessel-traffic-geoanalytics-engine-public)**  
I used this AIS vessel traffic dataset in my talk at the 2023 Esri Spain User Conference. The Python notebook shows how to reconstruct daily routes and identify prolonged stops with ArcGIS GeoAnalytics Engine and Apache Spark.

[Watch the talk from 2:10](https://www.youtube.com/watch?v=F03pu7ii2xA&t=130s)

## Conference Talks and Demos

**[AI and agents in maritime and port operations](https://www.geoexperiencecenter.com/video/ia-en-el-sector-maritimo-portuario)** · Esri Spain User Conference, 2026  
In *IA en el sector marítimo-portuario*, I explored how AI agents can use geospatial data to help port teams make operational decisions.

[Watch the talk in Spanish](https://www.geoexperiencecenter.com/video/ia-en-el-sector-maritimo-portuario) · Sign in to watch. If you don’t have an account, register for free with your email address.

**[Geospatial AI in ports](https://github.com/raulmf/socinfo-geospatial-ai-ports-2026-public)** · SOCINFO Madrid, 2026  
I showed how port teams can detect vessels in radar images, forecast sediment buildup and use AI agents to query maps.

[View the slides and video demos in Spanish](https://raulmf.github.io/socinfo-geospatial-ai-ports-2026-public/)

**[Port digital twins and the value of spatial information](https://github.com/raulmf/port-digital-twin-vigo-eclipse-2026-public)** · ATPYC, Vigo, 2026  
I use spatial digital twins to explore how the location and shape of real-world features affect decisions. In my Vigo talk, I showed how port teams can combine vessel movements, quay layouts and water depths to assess where a ship can berth. The interactive demo uses the same idea at street level. It shows how buildings and terrain changed which parts of Vigo had a clear view of the Sun during the 2026 solar eclipse.

[Explore Vigo in 3D](https://raulmf.github.io/port-digital-twin-vigo-eclipse-2026-public/eclipse.html) · [Watch the 72-second walkthrough](https://raulmf.github.io/port-digital-twin-vigo-eclipse-2026-public/media/Vigo-eclipse.mp4)

## Data Science Coursework

**[Professional Graduate-Level Certificate in Data Science](https://github.com/raulmf/data-science-certificate-coursework-public)**  
Harvard Extension School · 2016–2018 · 16 credits

- [Big Data Analytics](https://github.com/raulmf/data-science-certificate-coursework-public/tree/main/CSCI-E-63)
- [Principles of Big Data Processing](https://github.com/raulmf/data-science-certificate-coursework-public/tree/main/CSCI-E-88)
- [Elements of Data Science and Statistical Learning with R](https://github.com/raulmf/data-science-certificate-coursework-public/tree/main/CSCI-E-63C)
- [Introduction to Quantitative Methods for Economics and Other Quantitative Fields](https://github.com/raulmf/data-science-certificate-coursework-public/tree/main/STAT-E-104)
