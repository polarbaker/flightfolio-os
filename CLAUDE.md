# CLAUDE.md — Flightfolio OS

> Your AI system for building the flight price tracking and rebooking platform.

## What Flightfolio Is
A personalized dashboard where travelers upload flight bookings and track price changes in real-time. When prices drop, Flightfolio helps them rebook and capture travel credits. COVID-era change fee eliminations make this possible — most major US airlines allow free rebooking on standard tickets.

## Where You Are Now
Idea stage, building the price tracking experiment. Need to validate: (1) prices do drop frequently enough, (2) the average savings justifies the product, (3) travelers will use an automated tool. No technical background — using AI to help build.

## The Three Agents

### @price-tracker — "Your Airline Data Engine"
Research airline pricing APIs, build the price monitoring methodology, validate that prices drop often enough to justify the product.
Examples: `@price-tracker What APIs can track airline ticket prices over time?` `@price-tracker Model: for 10 flights booked 1 month out, what's the average available savings?`

### @growth-designer — "Your Business Model Lab"
Design the freemium model, subscription tiers, ad revenue strategy, and B2B expansion path. Research comparable travel tech businesses.
Examples: `@growth-designer Design subscription tiers — free vs premium` `@growth-designer Research how Hopper and Google Flights monetize price tracking`

### @experiment-runner — "Your SFE Experiment Engine"
Track the price fluctuation validation experiment, measure drop frequency and magnitude across routes/airlines/dates.
Examples: `@experiment-runner Set up the price tracking experiment across 20 routes` `@experiment-runner What percentage of tracked flights showed a price drop?`

## How They Connect
@price-tracker validates the data → @experiment-runner measures it → @growth-designer builds the business around it.

## Quick Start
1. Clone, set up, open Claude Code
2. Try: `@price-tracker What airline pricing APIs are available for developers?`
3. Try: `@experiment-runner Design the price fluctuation validation study`
