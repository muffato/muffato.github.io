---
title: CV
position: 2
---

# CV

## Wellcome Sanger Institute, Hinxton, United Kingdom

### Informatics Infrastructure Team Lead

_Since Feb 2021_

<u>Keywords</u>: Strategic thinking, Technical leadership, Systems design,
Mentorship, People management, Software development management, Operations
management, Recruitment, Documentation, User training and support.<br/>
<u>Team size</u>: 7 people.

I lead the Informatics Infrastructure team for the Tree of Life programme. The team:

- implements large-scale genome analysis pipelines for faculty teams;
- maintains the production environment (application deployment and pipeline orchestration);
- manages and curates metadata across our production systems.

I arranged the team's growth in two phases:

1. Establish the core systems infrastructure and framework, hiring DevOps, software development, and bioinformatics staff.
2. Expand capabilities for data curation, management, and analysis.

My ambition is to provide the most efficient platform for assembling and
[analysing genomes at an unprecedented scale](https://doi.org/10.5281/zenodo.8063873). The Tree of Life projects will generate tens of thousands of high-quality genomes in the coming years — more than have ever been sequenced. This is a challenging and exciting endeavour that will shape the future of biology.

We act as the interface between the Tree of Life teams (assembly production and faculty research) and Sanger’s IT teams, collaborating with informatics groups across other programmes.
Our work spans engineering, HPC, and large-scale analyses and data, with a strong emphasis on the FAIR principles, metadata tracking, and quality control.
The team supports the "Genome Engine" from beginning to end.

I lead the Genome After-Party initiative: the centralisation of standard genome analysis workflows, deploying core pipelines that run across all assemblies to cut redundant compute and storage across the community.
I'm especially proud to have introduced rigorous nf-core best practices (even [extending the tooling](https://doi.org/10.5281/zenodo.13913055)) and Nextflow pipeline standards into the programme ([talk](https://youtu.be/w4RGam3T8iQ?si=VClvr11swxxMbylO)).

I established [extensive pipeline development standards](https://pipelines.tol.sanger.ac.uk/docs/usage/gap_pipelines)
and [standardized output file-naming conventions](https://pipelines.tol.sanger.ac.uk/docs/usage/gap_conventions) for all Genome After-Party pipelines.
I designed the HPC directory architecture for all Tree of Life data and wrote a custom Python CLI to manage species, assembly, scratch, and pipeline output directories (including automated backups and integrity checks).
I designed the relational database schema to store all workflow outputs and link to metadata.

I made the strategic decision to adopt Kubernetes for containerised application deployment and `shpc` (Singularity HPC) for HPC software deployment.
I authored the installation guidelines defining clear boundaries across `shpc` containers, Conda environments, and bare-metal installations.
I also helped shift our teams' focus toward compute efficiency and green computing ([talk](https://youtu.be/e1UcnkI8-Fk?si=47r-wRJ3_SXHVKNM)),
cutting pipeline compute footprints by up to 40%.

In parallel, I serve as Head of Informatics for Tree of Life. In this role I represent and support Tree of Life informatics within the Institute by ensuring sufficient IT capacity and policy compliance, and by drafting strategy and policy documents for the department, the Institute, and partner projects such as ERGA ([links](https://zenodo.org/search?q=metadata.creators.person_or_org.identifiers.identifier%3A%220000-0002-7860-3560%22&f=resource_type%3Apublication)).

## European Bioinformatics Institute (EMBL-EBI), Hinxton, United Kingdom

I worked in the Comparative Genomics team of the Ensembl genome browser, aka _Ensembl Compara_. The team performed comparative analyses, developed new methods and algorithms (including API and database schema extensions), and applied them to new datasets. Scalability was a primary concern as we processed hundreds of genomes under tight timelines.

I also contributed to the development of the [eHive workflow manager](https://ensembl-hive.readthedocs.io), a system for creating and running workflows on distributed compute resources. eHive scheduled and executed the equivalent of over 1,000 CPU years of compute each year for Ensembl.

### Principal Developer

_Oct 2019 to Jan 2021_

<u>Keywords</u>: Development management. Technical leadership. Recruitment. Mentorship.
API development. Database design and optimisation. Workflow design and development.
User support (data, API, workflows).<br/>
<u>Team size</u>: 3 people.

In this role I transferred knowledge accumulated over eight years to the new Project Leader and developers, while supporting and overseeing software development ([details](https://doi.org/10.7490/f1000research.1118390.1)).

We initiated a major revamp of compute workflows and data storage to handle the scale of projects such as the Darwin Tree of Life, aiming to provide comparative analyses for tens of thousands of genomes and beyond.
I also advocated for and helped initiate a new [Ensembl core library in Python](https://github.com/Ensembl/ensembl-py).

I continued to maintain and contribute to the eHive workflow manager, ensuring it remained the most efficient solution for Ensembl's Comparative Genomics workflows.

### Project Leader

_May 2014 to Sep 2019_

<u>Keywords</u>: Project planning and management. Scientific and public communication. Technical leadership. Recruitment. Mentorship.
Development management. Reporting. Data-production planning and operational management.
API development. Database design and optimisation. Workflow design and development. Data
production under tight deadlines. Processing of large datasets. User support (data, API, workflows).<br/>
<u>Team size</u>: 5 people.

I managed the Comparative Genomics team for Ensembl, including development of the eHive workflow manager.

We integrated [TreeFam activities into Ensembl](https://doi.org/10.7490/f1000research.1112451.1) and prioritised scaling up analyses while [maintaining high data quality](https://f1000research.com/posters/6-1894), introducing [novel metrics](https://doi.org/10.7490/f1000research.1115084.1) to monitor performance.
We overhauled Ensembl Compara's core API, SQL database schemas, and eHive workflows, enabling tables to scale beyond 1 billion entries and boosting peak compute throughput from 200 to 6,000 concurrent tasks
Ensembl Compara was an active member of the international *Quest for Orthologs* consortium working group, helping establish automated QC, production testing, and standardized benchmarking for orthology prediction.

During this period we published landmark papers describing [comparative resources](https://doi.org/10.1093/database/bav096) and [ncRNA phylogenetic analyses](https://doi.org/10.1093/database/bav127).

Within eHive, I initiated support for additional programming languages, starting with Python,
which enabled teams to plan a gradual phase-out of Perl.
We authored an extensive user manual for eHive and provided technical support to other Ensembl teams.
I also added container support (via Docker Swarm) to allow eHive to run in cloud environments.

### Interim Manager

_May 2013 to May 2014_

<u>Keywords</u>: Development management. Reporting. Technical advisor. Data-production planning and operational management.
API development. Database design and optimisation. Workflow design and development. Data
production under tight deadlines. Processing of large datasets. User support (data, API, workflows).<br/>
<u>Team size</u>: 2 people.

I managed part of the Comparative Genomics team at Ensembl, including development of the [eHive workflow manager](https://doi.org/10.7490/f1000research.1111870.1), while continuing developer duties. Our work focused on reconstructing phylogenetic trees and gene families, improving the software, and delivering Ensembl API workshops.

### Software Developer

_Jan 2011 to May 2013_

<u>Keywords</u>: API development. Database design and optimisation. Workflow design and development. Data
production under tight deadlines. Processing of large datasets. User support (data, API, workflows).

I focused on the pipeline that reconstructs protein phylogenetic trees, reshaping the API, and improving the software. I also delivered Ensembl API workshops.

## École normale supérieure, Paris, France

### PhD student

_Sep 2006 to Dec 2010_

<u>Title</u>: Reconstruction of ancestral vertebrate genomes

I developed methods to infer the genome structure of ancestral species (the last common ancestors of groups of extant species — here ~50 vertebrates) at multiple scales (chromosome count, chromosome content, gene order). We also created a database and genome browser, [Genomicus](http://www.dyogen.ens.fr/genomicus/), to share the data. Because Genomicus uses Ensembl data, it is updated every two months after each Ensembl release.

Key &#x1F4D6; publications include a [review paper](https://doi.org/10.1002/bies.20707), a [methods paper](https://doi.org/10.1038/s41559-022-01956-z), and the [project website](https://doi.org/10.1093/bioinformatics/btq079).
The thesis (French) and presentation (English) are available [online](http://tel.archives-ouvertes.fr/tel-00552138_v1/).

# Education

|---|---|---|---|
| PhD | Bioinformatics | Sep 2006 to Dec 2010 | École normale supérieure, Paris, France |
| MSc | Bioinformatics | Sep 2005 to Aug 2006 | Évry university, France |
| Engineer MSc | Computer science, Software development, Mathematics | Sep 2003 to Aug 2006 | ensIIE, Évry, France |
| BSc | Mathematics | Sep 2004 to Jun 2005 | Paris Diderot university, France |
| Classes préparatoires | Mathematics, Physics, Computer science | Sep 2001 to Jun 2003 | Lycée Louis-le-Grand, Paris, France |

## Internships

### École Normale Supérieure, Paris, France

_Jun 2005 to Aug 2005_

I improved the user interface of [Exogean](https://doi.org/10.1186/gb-2006-7-s1-s7), a tool for annotating gene structures in eukaryotic genomic DNA, by developing a web interface that enabled remote use. The site presented a series of forms to guide users through data upload and configuration, then launched the analysis as a background job.

This experience was pivotal in steering my career toward bioinformatics.

<u>Technologies used</u>: PHP, XHTML, CSS

### Consultants Informatique Associés, Paris, France

_Jun 2004 to Aug 2004_

I worked on the leading project of the company: [OptikLeader](https://www.ciaparis.com/optikleader.html), a professional software for opticians.
This was my first ever contact with Java, which I quickly learned having practised C++ (on my personal time) for a number of years.

<u>Technologies used</u>: Java, Hibernate, PostgreSQL

# Certifications and training

## Managing Successful Programmes

_QA, 2024_

Course on programme management building on project management fundamentals. The principles and approaches helped in working with senior leaders and discussing change across large areas.

<u>Course URL</u>: [Website](https://www.qa.com/course-catalogue/courses/managing-successful-programmes-5th-edition-msp-foundation-and-practitioner-pbpmspfp/)

## Professional Scrum Master

_scrum.org, 2020_

Scrum is a leading Agile methodology. I briefly experimented with it in Ensembl Comparisons before adopting it more broadly in my Tree of Life team.

<u>Course URL</u>: [Website](https://www.scrum.org/courses/professional-scrum-master-and-product-owner-training)

## Project Fundamentals Qualification (PFQ) certification

_Association for Project Management (APM), 2017_

Course on project management. Principles from the course have been applied across Ensembl management layers to plan and manage development and other projects.

<u>Course URL</u>: [Website](https://www.apm.org.uk/qualifications-and-training/project-management-fundamentals/)

## "Policy manager" and "Antivirus Client Security"

_F-Secure Corporation, 2004_

Learned how to configure F-Secure software in enterprise contexts.
