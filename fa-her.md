# Improvements for Frontend Applications
## Improvements
* [Interaction]()
* [Reused bar component]()
* [More information in wiki]()
  * [Arguments for framework]()
  * [Struggles]()

## Interaction
### Update function
With help from an update function, you can change the data in the bar chart. You can switch between years to see the difference, as you can see in the gif below.

![RDW Bar Chart](https://imgur.com/DrefNQI.gif)

With the press on the code from the button below, all the data will change.
```Javascript
<input
  type="button"
  value="2013"
  @click="updateData2014"
/>
```

### Code to change the data.
```Javascript
   makeBarChart() {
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
      // aDdd the x Axis
      svg
        .append("g")
        .attr("transform", "translate(0," + this.height + ")")
        .call(d3.axisBottom(this.x));

      this.y = d3.scaleLinear().domain([0, 60]).range([this.height, 0]);

      // Add the y Axis
      this.yAxisG = svg.append("g").call(d3.axisLeft(this.y));
      this.svgElement = svg;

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
    }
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
## Update functions
I used this function multiple times, to change all the years. I tried to make just 1 function for all the years, but that did not work out. that is why I wrote the same function a multiple times. The names are `updateData2014(), updateData2015(), updateData2015(), updateData2018(), updateData2019()`. 
### Code to change the data.
```Javascript
updateData2014() {
      // Change year to 2014 and fetch js data
      this.year = "2014";
      let data = this.year2014;

      // Remove old rectangles and add new ones with new data
      d3.selectAll("rect")
        .data(data)
        .transition()
        .duration(1000)
        .attr("x", (d) => {
          return this.x(d.info);
        })
        .attr("width", this.x.bandwidth())
        .attr("y", (d) => {
          return this.y(d.value);
        })
        .attr("height", (d) => {
          return this.height - this.y(d.value);
        });
    }
```

### Information
```Javascript
// All the value texts changes
      d3
        .selectAll(".labelText")
        .data(data)
        .transition()
        .duration(1000)
        // When value is 0, delete the labels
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