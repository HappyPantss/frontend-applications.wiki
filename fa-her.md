# Improvements for Frontend Applications
## Improvements
* [Interaction](#interaction)
* [Reused bar component](#reused-bar-component)
* [Lifecyles](#lifecycles)
* More information in wiki
  * [Arguments for framework](https://github.com/HappyPantss/frontend-applications/wiki/Framework)
  * [Struggles](https://github.com/HappyPantss/frontend-applications/wiki/Process#struggles)

## Interaction
### Making the bar chart
### Assign data
```Javascript
      this.year = "2013";
      let data = this.year2013;

      // Format the data
      data.forEach((d) => {
        d.value = +d.value;
      });

      // Assign names to the info
      const xValue = (d) => d.info;
      const yValue = (d) => d.value;

      // Assign margins and paddings
      this.margin = { top: 10, right: 0, bottom: 30, left: 25 };
      this.padding = { x: 50, y: 20 };

      // Assign width and height
      (this.width = 895 - this.margin.left - this.margin.right),
        (this.height = 500 - this.margin.top - this.margin.bottom);

      this.svgElement = d3.select("#d3-chart");
```
### Assign svg
```Javascript
 // Make svg
      const svg = d3
        .select("#d3-chart")
        .attr("width", this.width + this.margin.left + this.margin.right)
        .attr("height", this.height + this.margin.top + this.margin.bottom)
        .append("g")
        .attr(
          "transform",
          "translate(" + this.margin.left + "," + this.margin.top + ")"
        );
```
### Setting the ranges
```Javascript
      // Set the ranges
      this.x = d3
        .scaleBand()
        .range([0, this.width])
        .domain(
          data.map((i) => {
            return xValue(i);
          })
        )
        .padding(0.1);
```
### Adding axis's
```Javascript
      // Add the x Axis
      svg
        .append("g")
        .attr("transform", "translate(0," + this.height + ")")
        .call(d3.axisBottom(this.x));

      this.y = d3.scaleLinear().domain([0, 60]).range([this.height, 0]);

      // Add the y Axis
      this.yAxisG = svg.append("g").call(d3.axisLeft(this.y));
      this.svgElement = svg;
```
### Making the rectangles
```Javascript
// Append the rectangles for the bar chart
      svg
        .selectAll(".bar")
        .data(data)
        .enter()
        .append("rect")
        .attr("class", "bar")
        .attr("x", (d) => {
          return this.x(d.info);
        })
        .attr("width", this.x.bandwidth())
        .attr("y", (d) => {
          return this.y(d.value);
        })
        .attr("height", (d) => {
          return this.height - this.y(d.value);
        })
        .append("title")
        .text((i) => {
          return xValue(i) + ": " + yValue(i) + " voorzieningen.";
        });
```
### Information
![Bar Chart Tooltip](https://i.imgur.com/TInSqbd.png)<br>
First I tried to add a tooltip using the function .on("mouseover"), but that was too difficult. Then I come up with an other option, that was putting the value on top of the bar.
```Javascript
      svg
        .selectAll(".labelText")
        .data(data)
        .enter()
        .append("text")
        .attr("class", "labelText")
        .text((d) => {
          if (d.value != 0) {
            return d.value;
          } else {
            return null
          }
        })
        .attr("text-anchor", "middle")
        .attr("x", (d, i) => {
          return i * (860 / data.length) + (500 / data.length - 1);
        })
        .attr("y", (d) => {
          return this.y(d.value) - 10;
        })
        .attr("font-family", "'Roboto', sans-serif")
        .attr("font-size", "0.8rem")
        .attr("font-weight", "400")
        .attr("fill", "white");
```

## Reused bar component
In my old code I made two components with the same code for the same bar chart with different data. Now I use 1 bar chart component.

## Lifecycles
In my project I use `mounted()`. This lifecycle hook makes sure it is not rendering during server-side. It happens when all of the things are loaded.
```Javascript
mounted() {
    this.makeBarChart();
  }
```