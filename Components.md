# Components

## Template
### BarChart
For the barchart, I made a component to use it everywhere I want.

The template uses a svg where I call in the chart.
```Javascript
<template>
  <div id="chart-wrapper">
    <svg id="d3-chart"></svg>
  </div>
</template>
```

## Script
### Data
The data that I use, can be found in allAreaData.js
```Javascript
export default {
  names: "BarChart",
  props: ["chartData"],
  data() {
    return {
      svgElement: Object,
      x: Function,
      y: Function,
      width: Number,
      height: Number,
    };
  },
}
```

### Chart
```Javascript
methods: {
makeBarChart() {
      let data = this.chartData;
      this.svgElement = d3.select("#d3-chart");

      // set the dimensions and margins of the graph
      const margin = {
          top: 10,
          right: 20,
          bottom: 30,
          left: 40,
        },
        width = 930 - margin.left - margin.right,
        height = 500 - margin.top - margin.bottom;

      // set the ranges
      const x = d3.scaleBand().range([0, width]).padding(0.1);

      const y = d3.scaleLinear().range([height, 0]);
```
### append the svg object to the body of the page
```Javascript
      // append a 'group' element to 'svg'
      // moves the 'group' element to the top left margin
      const svg = d3
        .select("#d3-chart")
        .attr("width", width + margin.left + margin.right)
        .attr("height", height + margin.top + margin.bottom)
        .append("g")
        .attr("transform", "translate(" + margin.left + "," + margin.top + ")");

      // format the data
      data.forEach(function (d) {
        d.value = +d.value;
      });

      // Scale the range of the data in the domains
      x.domain(
        data.map(function (d) {
          return d.startdataarea;
        })
      );

      y.domain([
        0,
        d3.max(data, function (d) {
          return d.value;
        }),
      ]);
},
```
### Appending the rectangles for the bar chart
```Javascript
      svg
        .selectAll(".bar")
        .data(data)
        .enter()
        .append("rect")
        .attr("class", "bar")
        .attr("x", function (d) {
          return x(d.startdataarea);
        })
        .attr("width", x.bandwidth())
        .attr("y", function (d) {
          return y(d.value);
        })
        .attr("height", function (d) {
          return height - y(d.value);
        })
        .on("mouseover", function () {
          d3.select(this).attr("opacity", "0.7");
        })
        .on("mouseout", function () {
          d3.select(this).attr("opacity", "1");
        });

      // add the x Axis
      svg
        .append("g")
        .attr("transform", "translate(0," + height + ")")
        .call(d3.axisBottom(x));

      // add the y Axis
      svg.append("g").call(d3.axisLeft(y));
      this.svgElement = svg;
      this.x = x;
      this.y = y;
      this.width = width;
      this.height = height;
```