# PowerPlantMatching Development Plan

## Context

PowerPlantMatching (PPM) is a toolset for cleaning, standardizing, and combining multiple power plant databases. As part of ongoing development, we're expanding PPM with OpenStreetMap (OSM) generator data to enhance coverage and data quality. While initial implementation has been completed ([[details here|Development-Plan#current-implementation-details]]), we're now planning the next phase of improvements.

This wiki outlines the development plan for addressing current challenges and improving the overall quality of PowerPlantMatching.

---

## Current Status

The OSM integration is currently functional but faces several limitations:

1. **Discarded Element Analysis**: Currently, discarded elements (e.g., generators within plants) aren't stored for further analysis
2. **API Rate Limiting**: Multiple requests might hit Overpass API limits
3. **Generator Clustering Uncertainty**: When clustering generators, it's difficult to determine if a cluster corresponds to a known power plant, represents a new facility, or corresponds to distributed generation
4. **Lower Relevance for OSM Data**: Collected OSM data lacks relevant fields that are present in other datasets (e.g., Efficiency, DateIn, DateRetrofit, DateOut)

Additionally, the core PowerPlantMatching framework relies on Java Duke for deduplication, which adds complexity to the development workflow.

---

## Development Focus Areas

### Improved OSM Data Integration

1. **Performance Improvements**
   - Simplify implementation by removing unnecessary features (clustering, capacity estimation)
   - Optimize API calls with caching and retry mechanisms
   - Implement batched processing for large geographic areas

2. **Discarded Element Analysis Framework**
   - Implement storage for excluded elements
   - Create analysis tools for discarded data patterns
   - Build statistical reporting for data quality assessment

3. **OSM Data Quality & Metadata Enhancement**
   - Establish collaboration with OSM-data team
   - Define standardized tagging guidelines including grid-connected vs. captive plants
   - Implement filters for distributed vs. centralized generation
   - Create documentation for mappers

### Modern Deduplication Framework

1. **Python-Based Replacement**
   - Evaluate Python alternatives to Java Duke, including Splink, Dedupe, Mismo, and Record Linkage Toolkit
   - Benchmark against current implementation
   - Implement chosen solution

### Developer Experience Improvements

1. **Code Quality Enhancements**
   - Set up mypy, ruff, and pre-commit hooks
   - Implement comprehensive docstrings
   - Configure CI/CD

2. **Documentation**
   - Comprehensive testing across datasets
   - Complete documentation for contributors and users

---

## Technical Details

### Discarded Element Analysis

The current implementation discards certain elements during processing (e.g., generators within power plant polygons to avoid duplication), but this information is not preserved. The proposed solution will:

- Create a storage mechanism for discarded elements
- Implement an analysis framework to categorize and understand these elements
- Generate statistical reports on data quality issues
- Provide visualization tools for spatial analysis of discarded data

### Performance Optimization

Current performance bottlenecks include:

- Inefficient API query patterns
- Unnecessary processing of clustering and capacity estimation

The optimization will focus on:

- Implementing query batching for large regions
- Removing non-critical features that don't add significant value

### Deduplication Approach

The current deduplication relies on Java Duke, which adds complexity to the development process. The evaluation of Python alternatives will consider:

- Match quality compared to current implementation
- Performance and scalability
- Ease of maintenance and extension
- Integration complexity with the existing codebase

The selected candidate will be benchmarked using a standardized test set derived from existing matched data.

---

## Collaboration Opportunities

### OSM Community Collaboration

To improve the quality of power plant data in OSM, we plan to:

- Create standardized tagging guidelines for power plants
- Develop documentation for OSM mappers
- Establish workflow for data quality feedback

### External Contributions

We welcome contributions in the following areas:

- Experience with deduplication/entity matching tools
- Expertise in OSM data extraction and processing
- Python development best practices
- Testing methodologies for data processing pipelines

---

## Success Metrics

The success of this development will be measured by:

1. **Performance**
   - Significant reduction in processing time for large datasets against current implementation.
   - Reduced API calls through improved caching

2. **Data Quality**
   - Comprehensive analysis of discarded elements
   - Improved data completeness across selected countries

3. **Code Quality**
   - Improved test coverage for core functionality
   - Zero dependency on Java components
   - Comprehensive type annotations

4. **User Experience**
   - Clear documentation for OSM data integration
   - Simplified API for common use cases

---

## Getting Involved

If you're interested in contributing to this development effort, please:

1. Join the discussion in this fork [[PowerPlantMatching GitHub issues](https://github.com/cdgaete/powerplantmatching/issues)](https://github.com/cdgaete/powerplantmatching/issues)
2. Check out the [[pypsa-meets-earth Discord server](https://discord.com/channels/911692131440148490/1062014998613868694)](https://discord.com/channels/911692131440148490/1062014998613868694) for collaboration
3. Review the current code and suggest improvements

We particularly welcome input on the following questions:

1. Do you have experience with Python-based deduplication tools? Any recommendations?
2. What's your experience with extracting power plant data from OSM?
3. How are you using PowerPlantMatching today, and what would make it more valuable?

---

## Current Implementation Details

The implementation uses a structured approach to extract, process, and integrate power plant data from OSM. Instead of using Geofabrik's Python SDK which would require downloading all data, we implemented a direct query approach using the Overpass API, allowing targeted data retrieval.

### Data Collection Architecture

The implementation features a two-class architecture:

1. **OverpassAPI**: Handles raw data retrieval, caching, and low-level operations
2. **PowerPlantExtractor**: Processes the data into structured power plant records

### Data Processing Hierarchy

The code implements a hierarchical processing approach according to OSM element's type:

1. **Relations** (highest priority): Complex objects that may contain multiple ways and nodes
2. **Ways**: Linear or polygonal features that may be part of relations
3. **Nodes** (lowest priority): Individual points

The implementation carefully tracks ways and nodes that belong to already processed relations to avoid duplication.

### Configuration Flexibility

The implementation allows configuring whether to process only plants (`power=plant`) or both plants and generators (`power=generator`) through the `plants_only` parameter in the configuration. Processing generators can be useful for identifying small-scale distributed generation not captured by the `power=plant` tag.

### Spatial Analysis Features

When processing generators, the code implements a spatial analysis:

1. **Plant Containment Check**: Generators within power plant polygons are excluded to avoid duplication
2. **Clustering**: Configurable clustering using DBSCAN with source-specific parameters (different for wind, solar, etc.)
3. **Capacity Estimation**: Two methods are supported:
   - Area-based estimation for solar (W/m²)
   - Default value assignment for wind and other sources
   - Direct capacity extraction when available in OSM tags

### Performance Optimization

The implementation includes caching mechanisms:
- In-memory caches for nodes, ways, and relations
- Persistent JSON caches to minimize redundant API calls between sessions
- Configurable refresh options to update data when needed

### Visualization Support

The implementation includes Plotly-based visualization for generator clusters, supporting analysis of spatial distribution patterns of different generation types.
