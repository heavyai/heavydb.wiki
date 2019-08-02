# OmniSciDB Architecture Overview

![OmniSciDB Architecture](https://www.omnisci.com/contentassets/f4aca4cb63ef4b7b940d7c29d9111b3f/os_marketecture-diagram.png)

# Brief Explanation of Architecture:

Omnisci provides a comprehensive platform for data analysis.

* [OmniSciDB](https://github.com//omnisci/omniscidb/wiki/OmniSciDB-Overview): an open source SQL engine. This open source project does not require a license, and does not include OmniSci Immerse or Rendering. 
* [OmniSci Render](https://www.omnisci.com/docs/latest/1_overview.html): server-side rendering. This functionality is only available in the licensed product.
* [OmniSci Immerse](https://www.omnisci.com/docs/latest/3_0_analytics.html): web-based data visualization. This functionality is only available in the licensed product.

For a complete overview, please visit the [OmniSci website.](https://www.omnisci.com/docs/latest/1_overview.html)

# Video Overview
* [OmniSci Architecture Overview - Data Processing](https://www.youtube.com/watch?v=hNjZtUijGU0): High-level overview of how OmniSciDB processes SQL queries on billions of rows at the speed of curiosity.
* [OmniSci Architecture Overview: Data Storage](https://www.youtube.com/watch?v=IHoVTlk30h4): High-level overview of how data is stored in OmniSciDB.

# Rationale for architecture

OmniSciDB is designed to deliver: 
* high performance, 
* rapid query compilation, 
* query vectorization, and 
* advanced memory management

# Technical Strengths
* Native SQL - With native SQL support, OmniSciDB returns query results hundreds of times faster than CPU-only analytical database platforms.
* Geospatial Data - OmniSciDB can store and query data using native Open Geospatial Consortium (OGC) types, including POINT, LINESTRING, POLYGON, and MULTIPOLYGON.
* GPU processing - Developers can quickly and interactively calculate distances between two points and intersections between objects.

# Technical Limitations
* Known issues and limitations of OmniSciDB an be found by visiting the [OmniSci website](https://www.omnisci.com/docs/latest/7_known_issues.html).

For more information, please see the [Documentation](https://github.com//omnisci/omniscidb/wiki/OmniSciDB-Documentation) for technical specifications and detail.