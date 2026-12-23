---
layout: single
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

## Education

**MS in Geography and Environment (Mixed Mode)**, Aug 2025 – Nov 2026<br>
Shahjalal University of Science and Technology, Sylhet, Bangladesh. CGPA 3.65 / 4.00<br>
Thesis: [Seasonal Water Paradox and Compound Hydroclimatic Risk Regimes in Bangladesh's Teesta River Basin: A Multi-Source Remote Sensing and Machine Learning Assessment](https://drive.google.com/file/d/1w-O7oJ8jgObUzvtMe8VhtuLcTHvOO_4q/view?usp=sharing)

**BSc in Geography and Environment**, Feb 2020 – Jul 2025<br>
Shahjalal University of Science and Technology, Sylhet, Bangladesh. CGPA 3.62 / 4.00<br>
Research project: [What Shapes Earthquake Risk in Bangladesh? Geospatial Insights from Physical and Social Factors Using a Spatial Meta-Regression Approach](https://drive.google.com/file/d/19F2S4iPMYGQ3waHf5sSjGPxxNi88a2rc/view?usp=sharing)

## Work experience

**GIS Analyst (Part-time Freelancer)**, Sep 2025 – Present<br>
SPEKTER GmbH, Herzogenaurach, Germany

* Support hydrological and hydraulic modelling and GIS-based spatial analysis with SMS and the MIKE suite for water-infrastructure and flood-risk projects.

**Research Assistant**, Sep 2022 – Jul 2025<br>
Department of Geography and Environment, Shahjalal University of Science and Technology, Sylhet, Bangladesh

* GIS and remote sensing data processing and geospatial and statistical analysis (ArcGIS Pro, QGIS, Google Earth Engine) supporting departmental research on flood, earthquake and climate-risk assessment.
* Applied machine learning and explainable AI methods (Random Forest, XGBoost) to hazard susceptibility mapping and risk modelling.
* Co-authored and contributed to peer-reviewed manuscripts, including Q1 outlets.

## Skills

* **GIS and remote sensing:** ArcGIS Pro, ArcMap, QGIS, Google Earth Engine, Earth observation, geospatial and statistical analysis
* **Hydrological and hydraulic modelling:** SWAT+, hydrological process analysis, watershed digital twin, MIKE Zero, MIKE FLOOD, MIKE 11, MIKE 21, MIKE+, HEC-RAS, Delft3D, HydroAS
* **Hydroclimatic and EO analysis:** streamflow modelling, water-balance analysis, MODIS ET, SMAP soil moisture, ERA5-Land, CHIRPS
* **Programming and data analysis:** R, Python, explainable AI (SHAP), time-series analysis, uncertainty analysis, Google Earth Engine (JavaScript)
* **Graphics and software:** Adobe Illustrator, Adobe Photoshop, Civil 3D, Microsoft Office Suite
* **Languages:** English (fluent), Bengali (native)

## Publications

{% assign pubs = site.publications | sort: "order" %}
{% for post in pubs %}1. {{ post.citation | replace: "*", "\*" }}
{% endfor %}

## Conferences

{% assign talks = site.talks | sort: "order" %}
{% for post in talks %}1. {{ post.authors | replace: "*", "\*" }} {{ post.title }}. *{{ post.venue }}*, {{ post.location }}, {{ post.date_text }}. {{ post.type }}.
{% endfor %}

## Leadership

* General Secretary, YouthMappers at SUST, Apr 2024 – present
* President, Tangail Students' Association, SUST, Feb 2024 – Mar 2025
* Asst. General Secretary, GEE Society, SUST, Jul 2023 – Oct 2024

## Awards

* SUST Higher Education Fellowship/Scholarship, Shahjalal University of Science and Technology, 2026
* University Merit Scholarship, Shahjalal University of Science and Technology, Fall 2019 – Spring 2020

## Courses and training

* R Programming for Data Analytics, Cognitive Solution Bangladesh, Mar 2025
* GIS Analysis with GeoPandas (Python), GeoDelta Labs, online, Feb 2025
* Programming with Python, EDGE IICT, SUST, Dec 2024
* ArcGIS Pro for Regional Planning, GEE Society, SUST, Jul 2024

## References

* **Dr. Md. Anowarul Islam**, Associate Professor, Dept. of Geography and Environment, SUST. [anowar-gee@sust.edu](mailto:anowar-gee@sust.edu)
* **Md. Najmul Kabir**, Assistant Professor, Dept. of Geography and Environment, SUST. [n.kabir-gee@sust.edu](mailto:n.kabir-gee@sust.edu)
* **Md. Salman Syed Sani**, Lecturer, Dept. of Geography and Environment, SUST. [salman-gee@sust.edu](mailto:salman-gee@sust.edu)
