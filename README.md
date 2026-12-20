# The Search for the Right Energy Mix: Putting a Microgrid to the Test

### Exploring how renewable energy can power remote communities through simulation and experimentation.

## About the Project

What does it take to build a reliable energy system for a remote island?

That's the question I explored in this project, focusing on Ouessant Island, France. I worked on replicating and investigating a wind-solar microgrid using Python and Microgrids.py, looking at how renewable energy, battery storage, and diesel generation work together to meet electricity demand.

But I didn't want to stop at just reproducing the original model. I wanted to understand *why* the system performed the way it did, where it could improve, and what would happen if I changed different parts of it.

## Why I Chose This Project

As part of my ongoing experience with The Knowledge Society (TKS), I've been exploring real-world problems where technology and engineering can make a difference.

I've always been interested in how we can use engineering to tackle challenges around sustainability, and energy systems seemed like a fascinating place to start.

This project gave me the opportunity to explore that interest hands-on — not just by studying how a microgrid works, but by experimenting with it, questioning its limitations, and finding ways it could potentially be improved.

It's also been a learning experience in Python, computational modelling, and analysing real-world engineering problems.

## What I Explored

- Replicating the original microgrid simulation.
- Comparing solar and wind energy availability throughout the year.
- Investigating why renewable energy was being wasted.
- Testing different solar, wind, and battery capacities.
- Exploring how diesel generator capacity affects reliability.
- Running sensitivity tests to see how the system responds to changing conditions.

## Some Interesting Findings

My baseline simulation achieved **75.31% renewable energy contribution**, with zero load shedding.

One of the most interesting things I found was that a major reason for renewable energy spill was the battery frequently being almost full when excess energy was available.

After testing different configurations, I identified an alternative that achieved:

- **85.56% renewable energy contribution**
- **Zero load shedding under baseline conditions**
- **Lower net present cost than the original configuration**

It was interesting to see how changing just one part of the energy mix could affect the performance of the entire system.

## Tools Used

Python
NumPy
Matplotlib
Microgrids.py
Jupyter Notebook


This project is part of my ongoing exploration of sustainable energy, engineering, and using technology to tackle real-world challenges.
