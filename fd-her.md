# Improvements for Frontend Data
## Improvements
* [Update function](#update-function)
* [Style](#style)
* [More information in wiki]()

## Interaction
### Update function
With help from an update function, you can change the data in the bar chart. You can switch between years to see the difference, as you can see in the gif below.

![RDW Bar Chart](https://imgur.com/DrefNQI.gif)

I used this function multiple times, to change all the years. I tried to make just 1 function for all the years, but that did not work out. that is why I wrote the same function a multiple times. The names are `updateData2014(), updateData2015(), updateData2015(), updateData2018(), updateData2019()`. 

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
## Style
The style has improved since last time, I used some colors on hover and active.
![Style](https://i.imgur.com/KPqiDE0.png)