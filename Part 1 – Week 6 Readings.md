# Part 1 – Summary of Week 6 Readings

## Overview

The Week 6 readings focus on the construction of knowledge graphs, emphasizing schema design, ontology engineering, entity resolution, and data integration pipelines. The chapter highlights that knowledge graphs are not merely collections of triples but carefully engineered semantic systems that require principled modeling decisions to ensure scalability, interoperability, and reasoning capability (Kejriwal, Knoblock, and Szekely 2021).

## Key Ideas

### Ontology Design and Schema Modeling

A knowledge graph relies on a well-defined ontology to specify entity classes, relationships, constraints, and domain semantics. Ontologies provide the formal vocabulary that ensures semantic consistency across heterogeneous datasets. Standards such as RDF and OWL, developed by the World Wide Web Consortium (W3C 2014), support machine-readable semantics and enable reasoning over graph data.

Effective ontology design requires balancing expressiveness and computational efficiency. Overly complex schemas may hinder reasoning performance, whereas overly simple schemas may fail to capture domain nuance.

### Entity Resolution and Data Integration

Real-world data sources often contain duplicate, ambiguous, or inconsistent entity references. Entity resolution techniques reconcile multiple references to the same real-world object, thereby improving graph reliability and preventing semantic fragmentation. Christen (2012) discusses probabilistic and rule-based approaches to record linkage that are foundational for high-quality graph construction.

In financial contexts, entity resolution is especially critical when integrating corporate filings, earnings data, market feeds, and news sources, where company names may appear in varying formats.

### Knowledge Graph Construction Pipelines

The chapter outlines a structured pipeline for knowledge graph construction consisting of data extraction, transformation, entity linking, schema alignment, and storage. This pipeline architecture ensures systematic ingestion of heterogeneous data sources and provides a scalable foundation for analytics.

Large-scale systems such as DBpedia and enterprise knowledge graphs rely on these disciplined workflows to maintain consistency and extensibility.

## Application to Term Project

In the financial knowledge graph term project, ontology design defines core classes such as Company, FinancialStatement, MarketIndicator, and NewsArticle. Entity resolution ensures consistent identification of firms across SEC filings, stock tickers, and media mentions. A structured ingestion pipeline integrates structured financial metrics with textual sentiment signals, establishing the semantic backbone for downstream reasoning.

## References

Christen, Peter. 2012. *Data Matching: Concepts and Techniques for Record Linkage, Entity Resolution, and Duplicate Detection*. Berlin: Springer.

Kejriwal, Mayank, Craig A. Knoblock, and Pedro Szekely. 2021. *Knowledge Graphs: Fundamentals, Techniques, and Applications*. Cambridge, MA: MIT Press.

W3C. 2014. “RDF 1.1 Concepts and Abstract Syntax.” https://www.w3.org/TR/rdf11-concepts/.