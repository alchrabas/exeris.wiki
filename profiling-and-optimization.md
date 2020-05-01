"premature optimization is the root of all evil"
================================================


With that in mind, it's still worth creating a list of most likely bottlenecks in the application, **but not trying to optimize them before they are confirmed and significant**.

1. Translation system (i18n) - cache in redis
2. EntityType and Entity property checks - cache in redis (especially static EntityTypeProperty)
3. EntityType being part of a TypeGroup - cache in redis (it's static)
4. Proximity check (especially for map) - no solution


There is a problem in profiling flask application to take the data from all requests. The best solution so far is just to run the python interpreter for webserver/scheduler with cProfiler, like that:
python3 -m cProfile -s cumtime scheduler.py 1> profiler.out
See #113
