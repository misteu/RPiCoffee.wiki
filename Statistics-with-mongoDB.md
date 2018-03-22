MongoDB is running right now on the RaspberryPi and I am able to interact with it via thy pymongo-module. I am planning to render some statistics via a JavaScript library.

I reviewed the following:
* chartist
* chart.js
* echarts
* plotly

Results so far: 
* chartist is very charming because of its small size (52kb for CSS+JS files), but there has to be added some external stuff for Tooltips and labeling
* echarts is quite small (285kb) but it does not behave responsive like the others.
* plotly offers to much stuff I do not need and is to heavy with 2.5MB.
* chart.js offers pretty much anything I want and its syntax is quite nice in my opinion. The only disadvantage is it's size of 404kb
