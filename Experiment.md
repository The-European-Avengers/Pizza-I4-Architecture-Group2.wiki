# I4 Pizza Factory — Experiment Documentation

This page is the main entry point for all documentation related to the I4 Pizza Factory latency-validation experiment. The content is organized modularly so that each topic can be maintained independently while remaining easy to navigate.

---

## 1. Experiment Design and Analysis

This section describes how the experiment was planned, executed, and analyzed. It focuses on the validation of non-functional requirements related to system latency.

### 1.1. Experiment Scope and Design

Provides the formal definition of the latency NFR being tested, including:

* Null and alternative hypotheses
* Dependent and independent variables
* Experimental setup and statistical design

**Reference:**
[[ExperimentScope]]

---

### 1.2. Execution and Automation

Includes all steps, scripts, and commands used to deploy:

* Microservices (Go, Python, C#)
* Kafka clusters and topics
* KSQLDB streams/tables

Also covers how to run the experiment end-to-end and how to clean up the environment afterward.

**Reference:**
[[ExperimentExecution]]

---

### 1.3. Data Analysis Methods

Describes the techniques used to analyze collected latency data. Covers:

* Statistical analysis methods
* Usage of the Order Latency and Pizza Latency datasets
* How to retrieve the data via FastAPI endpoints

**Reference:**
[[DataAnalysis]]

---

## 2. System Implementation and Technology Stack

This part documents the actual system used to run the experiment, including service responsibilities and the overall architecture.

### 2.1. System Overview and Technology Stack

Covers:

* Architecture diagram and folder structure
* Technology stack

  * C# for the dough machine
  * Python for the sauce machine
  * Go for the pizza assembly line

**Reference:**
[[ExperimentImplementation]]

---

### 2.2. Kafka Topics and Message Schemas

Documents each Kafka topic and the JSON structure of messages used by the microservices. For each topic:

* Purpose
* Producer and consumer services
* JSON schema with fields and types

**Reference:**
[[ExperimentImplementation]]

---

### 2.3. KSQLDB Streams and Tables

Contains declarative definitions of all KSQLDB objects used to process event data. Includes:

* Stream and table definitions
* Keys and partitions
* Materialization of latency views

**Reference:**
[[ExperimentImplementation]]

---

## 3. Data and Configuration

This section holds the configuration data for the production environment.

### 3.1. Pizza Menu and Recipe Structure

Defines the standardized recipe JSON format, including fields such as:

* name
* sauce
* cheese
* meat
* veggies

**Reference:**
[[PizzaMenu]]


---

### 3.2. Ingredient Inventory

Lists all ingredients supported by the automated dispensing machines:

* Sauces
* Cheeses
* Meats
* Vegetables

**Reference:**
[[PizzaMenu.md]]
