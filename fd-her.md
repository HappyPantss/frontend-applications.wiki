# Improvements for Frontend Data
## Improvements
* [Update function](#update-function)
* [Data](#data)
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
## Data
### Making the data
The next code examples are from the data from 2013. In all the 5 years, the array is the same, but the data is different. And all the lines are the same, but with an other name.
```Javascript
export default [{
        "info": "Januari",
        "value": 0,
    },
    {
        "info": "Februari",
        "value": 0,
    },
    {
        "info": "Maart",
        "value": 0,
    },
    {
        "info": "April",
        "value": 0,
    },
    {
        "info": "Mei",
        "value": 0,
    },
    {
        "info": "Juni",
        "value": 0,
    },
    {
        "info": "Juli",
        "value": 0,
    },
    {
        "info": "Augustus",
        "value": 0,
    },
    {
        "info": "September",
        "value": 7,
    },
    {
        "info": "Oktober",
        "value": 3,
    },
    {
        "info": "November",
        "value": 20,
    },
    {
        "info": "December",
        "value": 0,
    }
]
```
### Collecting data
`BarChart.vue`
```Javascript
import year2013 from "../helpers/2013";

export default {
  names: "BarChart",
  props: {
    data: {
      type: Array,
      required: true,
      },
   },
}
```
### Data property
```Javascript
  data() {
       return {
         year: "2013",
         svgElement: Object,
         x: Function,
         y: Function,
         width: Number,
         height: Number,
         year2013: year2013,
     };
```
### Method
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
```

## Style
The style has improved since last time, I used some colors on hover and active.
![Style](https://i.imgur.com/KPqiDE0.png)