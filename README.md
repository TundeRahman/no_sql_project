# Fast Customer Activity Lookups with Apache Cassandra

**Designing a database around the questions the business asks.**

When activity data grows quickly, one general-purpose table can become slow and costly to query. This project takes a different route: start with the questions, then build a table that answers each one directly.

## The business problem

A music streaming company (Sparkify, a fictional company) collects user activity in daily CSV files. Its analysts need quick answers about what was played in a session and who played it, but the files can't be queried.

## What I built

1. **Combined** the daily files: 8,056 raw records.
2. **Cleaned** them by removing records with no song play, which left 6,820.
3. **Modelled** one Cassandra table for each business question.
4. **Loaded and tested** each table with a real query.

| Business question | Table | Organised by |
|---|---|---|
| What was playing at a given point in a session? | `user_song_sessions` | Session, then position in session |
| What did a user play in a session, in order? | `query2` | User and session, then position |
| Which users listened to a particular song? | `song_and_user` | Song, then user |

## How this applies to your business

This approach suits high-volume data with predictable questions:

- **Retail:** a customer's recent orders or browsing history
- **Financial services:** transactions by account and date
- **Operations:** sensor or device readings by site
- **Support:** every interaction in a customer's case

It is not the right choice for every problem. If your team needs open-ended reporting, a [data warehouse](https://en.wikipedia.org/wiki/Data_warehouse) usually fits better. Helping you choose is part of the work.

## Explore it

Open [`No_SQL_Project.ipynb`](No_SQL_Project.ipynb) to read the full process with its results. To run it, you need Python, a local Cassandra instance, and the course's `event_data` folder, which is not included here.

## What I would add for a production client

- Replication across several servers (this demo uses one copy)
- Prepared statements and batch loading for speed
- Clearer table names and automated data checks

## About this project

Built for Udacity's Data Engineering with AWS Nanodegree, using course-provided data. It is a demonstration, not client work.

## Work with me

I'm Babs (Tunde Rahman), a data analytics consultant and CBAP-certified business analyst based in Calgary, Canada.

[babsanalytics.com](https://babsanalytics.com) · [LinkedIn](https://linkedin.com/in/tundehassanrahman)
