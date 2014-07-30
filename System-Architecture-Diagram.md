This is a system architecture diagram for OTM2.

![otm2 system architecture diagram 1](https://cloud.githubusercontent.com/assets/2013555/3755101/af1adc12-1821-11e4-9974-5d21db21e1a6.png)

Changes from [the OTM1 architecture](https://github.com/OpenTreeMap/OpenTreeMap/wiki/System-Architecture-Diagram) include:

* Tilecache and Geoserver are no longer used in OTM2.
* Instead, for generating map tiles and serving them over TMS, there's a custom built [otm2-tiler](http://github.com/OpenTreeMap/otm2-tiler) project written in Node.js, itself based off of CartoDB's [Windshaft](http://github.com/CartoDB/Windshaft). The otm2-tiler relies upon both a running Redis server and PostgreSQL.
* In OTM1, ecosystem services calculations (CO2, stormwater, electricity savings, etc, currently based off of [i-Tree Streets](http://www.itreetools.org/streets/index.php)) were done in Python/Django. In OTM2, this work has been separated out wholly into the new [Go-based](http://golang.org/), custom built [ecobenefits service](http://github.com/OpenTreeMap/ecobenefits). The ecobenefits service exposes its data and calculations via a ReST/JSON API that the OTM2 Django app communicates with and consumes. In theory, any project interested in ecosystem services calculations for trees could use the ecobenefits service independently of the other OpenTreeMap components.
* The [Celery](http://www.celeryproject.org/) task queue communicates with both Redis and Django for caching purposes, and processing large search exports.