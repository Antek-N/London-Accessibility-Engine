# London 15-Minute City: Accessibility Gap Analysis

> [!WARNING]  
> Work in Progress. This documentation describes the planned architecture and methodology.

---

## 🎯 PROJECT OBJECTIVE

The goal of this project is to precisely identify "service gaps" (blind spots) across  
Greater London. The analysis focuses on high-density areas that do not meet the  
15-minute city urban planning standards.

We examine pedestrian and multimodal (public transport-supported) accessibility  
to three key service categories:

- **Healthcare:** Pharmacies and GP surgeries (clinics).  
- **Essential Retail:** Grocery stores and supermarkets.  
- **Recreation:** Parks and green spaces.  

---

## 🏗️ DATA ARCHITECTURE (INPUT)

The project integrates multi-source data to build a high-fidelity mobility model:

- **Road Network (OSM):** OpenStreetMap data subjected to topological cleaning  
  (vertex snapping, removal of isolated segments, maintaining main graph consistency).  

- **Public Transport (GTFS):** Full data packages from Transport for London (TfL).  

- **Points of Interest (POI):** Layers for pharmacies, clinics, shops, and parks acquired  
  via the Overpass Turbo API (GeoJSON) or official UK government open data for London.  

- **Demographics:** Population density data in raster format (WorldPop) mapped onto  
  a hexagonal analysis grid.  

---

## ⚙️ THE CORE (COMPUTATIONAL ENGINE)

The heart of the project is a Multimodal Network Dataset built in ArcGIS Pro  
using the Network Analyst extension. This dataset dynamically links pedestrian  
infrastructure with public transport schedules.

### Computational Strategy:

- **Tool:** arcpy.nax.OriginDestinationCostMatrix – enables mass calculation of  
  the shortest travel times within the network.  

- **Direction:** Towards Facility – modeling the realistic time it takes for a  
  user to reach a stop and wait for a specific service.  

- **Time Granularity:** Sampling every 10 minutes within a time window (06:00 – 22:00).  

- **Unit of Analysis:** A grid of ~80,000 hexagons (150m side length) covering Greater London.  

---

## 🚀 INFRASTRUCTURE AND OPTIMIZATION

Due to the massive scale of computation (80,000 origins × 96 time intervals),  
the project utilizes:

- **Cloud Computing:** An Azure environment for high-performance computing power.  

- **Multiprocessing:** Parallel processing of analyses for specific hours across  
  multiple vCPU cores (e.g., 16 simultaneous processes).  

- **Performance Hack:** Utilizing the `memory\` workspace for intermediate results.  
  Storing the OD Matrix directly in RAM eliminates I/O bottlenecks.  

---

## 📊 METRICS AND RESULTS ANALYSIS

The project calculates two advanced indices:

### 1. Reliability Index (RI)

The percentage of sampled hours during which a specific point had guaranteed  
access to a service in under 15 minutes.  

```
RI = (n_t < 15 / N_total) * 100%
```

### 2. Priority Intervention Index (PI)

```
PI = Population_Density * (1 - Average_Accessibility)
```

---

## 🏁 PLANNED FINAL OUTPUT

- **Interactive Bivariate Map:** A visualization developed in ArcGIS Experience Builder,  
  showing the correlation between population density and transport exclusion.  

- **Ranking Report:** A comprehensive list of areas requiring immediate urban  
  intervention (e.g., increasing bus stop density or providing business incentives).  
