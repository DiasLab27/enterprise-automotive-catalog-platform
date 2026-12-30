# Business Problem

## Context

An Automotive Data Provider builds catalogues that say which part fits which vehicle. Suppliers send parts data. Marketplaces and other partners consume the result. The catalogue is currently produced **once a month**. The business wants an updated catalogue within **a few hours**.

## Two different facts that are easily confused

| | Known | Meaning |
|---|---|---|
| Generation frequency | Monthly | How often a catalogue is released |
| Computation duration | **Unknown** | How long the machines work |

A monthly rhythm may come from slow computation. It may also come from manual checks, supplier calendars, extraction limits or approval steps. If computation takes 40 minutes inside a three-week process, a faster engine changes nothing. **The first deliverable is therefore a timed map of the current process.**

## Why the calculation is difficult

| Difficulty | Example |
|---|---|
| Relationships multiply | One oil filter fits hundreds of vehicle configurations |
| Rules contain exceptions | "All engines except diesel, from March 2019" |
| Empty can mean "all" | A missing engine code may mean every engine or an unknown value |
| Data arrives from many owners | Supplier codes, units and quality differ |
| Errors have consequences | A wrong brake part is a safety and return-cost problem |

## Known environment

The need explicitly names AWS, Glue, S3, Lambda, MongoDB, PySpark, Terraform, data quality, deployment automation and documentation. Hosting mode and version of MongoDB, volumes, current jobs and team size are unknown.

One earlier note speaks of millions of parts and tens of thousands of vehicles. It is an order of magnitude from the author's notes, not a measurement.

## Central question

> How can a monthly catalogue generation become a platform able to publish updated catalogues within a few hours, while controlling cost, risk and operational complexity?

Short answer: measure first, calculate only what changed, verify it with rules, and publish a complete version with a single switch.
