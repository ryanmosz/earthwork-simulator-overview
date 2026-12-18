# Earthwork Simulator

A loader can dig a pool to exactly the right depth and leave itself no way out. I built Earthwork Simulator to explore how the order of cuts and fills affects whether a crew can finish a job.

[Try the simulator](https://earthwork-simulator.vercel.app/) · [View the project in my portfolio](https://ryan-moszynski.vercel.app/#work/earthwork-simulator)

## The clubhouse job

Choose **Clubhouse Pad · Stepped Pool** and select **Run Rules-Based Planner**. Watch the loader use soil from the pool to raise the neighboring building pad. To reach the deeper cuts, it builds temporary ramps. It has to reclaim that material on the way out.

![A track loader cuts the stepped pool beside the building pad](media/clubhouse-cut.jpg)

## How I separate planning from simulation

I built a rules-based planner as a baseline for evaluating AI-assisted plans. Both work against the same deterministic simulation engine. The planner chooses a strategy. The engine calculates routes, checks reach and bucket capacity, and accounts for the soil as the terrain changes. A move can pass every check and still leave the loader stranded several moves later.

The rules-based example runs in the browser. AI planning is available by invitation.

## What counts as finished

In my rules-based run, the loader took 1,031 actions. All 42 target cells reached grade, all 384 units of excavated soil ended up on the pad, and the loader parked with an empty bucket.

![The completed clubhouse job with the pool and pad at grade and the loader parked](media/clubhouse-grade.jpg)

*This is a simplified planning simulation. It does not control real equipment. The source code is private.*
