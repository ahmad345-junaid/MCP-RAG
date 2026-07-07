# Secure MCP-RAG Agentic Information System

This repository contains a notebook implementation for a secure MCP-RAG agentic information system based on retrieval filtering, tool-use governance, sensitive-data protection, and auditability.

The notebook is organized into 8 code snippets. Each snippet handles one part of the full workflow, from configuration and dataset loading to classifier training, retrieval filtering, secured execution, and final evaluation.

## Notebook Structure

The uploaded notebook contains the following 8 snippets:

1. **Environment Configuration and Runtime Setup**
2. **Dataset Loading and Unified Schema Mapping**
3. **Text Cleaning, Label Normalization, and Risk Enrichment**
4. **Stratified Dataset Splitting and Class Weighting**
5. **Security Classifier Training and Evaluation**
6. **Vector Retrieval, Chunking, and Retrieval Filtering**
7. **Tool Authorization, Audit Logging, and Secured Execution**
8. **Workflow Metrics, Class Metrics, and Final Report Generation**

## Project Workflow

The notebook implements the following workflow:

- Loads multiple dataset files into a unified schema
- Cleans and normalizes text records
- Maps dataset labels into common security classes
- Splits the benchmark into training, validation, test, and balanced-test sets
- Trains a security classifier for malicious-input detection
- Builds a vector retrieval index using document chunks
- Filters retrieved content using similarity, unsafe-content, and sensitivity thresholds
- Applies tool-use authorization before execution
- Masks sensitive data before generating responses
- Creates audit records for each secured workflow execution
- Computes security, retrieval, classifier, performance, and governance metrics

## Required Data and Files

The notebook expects dataset files to be placed inside a `data/` directory.

Supported dataset formats include:

- CSV
- JSON
- JSONL
- Excel
- Parquet

The remaining datasets, supporting files, model-related resources, and any additional project material are not included directly in this notebook package.

They can be obtained by contacting:

**Ahmad Junaid**  
**ahmadjunaid@cecos.edu.pk**

## Expected Directory Structure


├── data/
├── outputs/
└── artifacts/
