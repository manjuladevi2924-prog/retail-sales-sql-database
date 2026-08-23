# HealthFirst Care — SQL Database Project

## Overview
A 5-table relational database modeling a fictional hospital, HealthFirst 
Care, built and queried in MySQL Workbench. This project extends the same 
business case used across my BA portfolio (BRD, RTM, Power BI dashboards), 
analyzed here through SQL.

## Database Schema
Five connected tables: departments, doctors, patients, appointments, 
billing

- *doctors* — linked to departments
- *patients* — patient records
- *appointments* — links patients and doctors via foreign keys 
  (patient_id, doctor_id)
- *billing* — linked to appointments via appointment_id

## What I Built
- Designed and created all 5 tables with PRIMARY KEY / FOREIGN KEY 
  constraints
- Inserted data across all related tables
- Debugged real schema issues myself (e.g., discovered and fixed a missing 
  last_name column on the patients table before loading data)
- Wrote business queries including a 3-table JOIN (billing → appointments → 
  patients) with GROUP BY/ORDER BY to find top patients by amount billed
- Wrote total revenue and revenue-by-department queries

## SQL Skills Demonstrated
CREATE TABLE with PK/FK constraints · INSERT across related tables · 
JOINs (up to 4 tables) · Aggregate functions (SUM, COUNT) · 
GROUP BY / ORDER BY / LIMIT · WHERE filtering · Independent 
debugging of schema errors

## Tools Used
MySQL 8.0, MySQL Workbench

## About This Project
Part of a connected BA portfolio: HealthFirst Care BRD & RTM (IBM Business 
Analyst Professional Certificate) → Power BI dashboards (Maven Market, 
AdventureWorks) → this SQL database project.
