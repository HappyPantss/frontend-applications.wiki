# Improvements for Frontend Applications
## Feedback
"Verhaaltje is er maar geen interactie mogelijk. Component voor bar niet reused. Gebruiker kan state niet beinvloeden. Wiki bijna helemaal leeg. Geeft aan dat het een struggle was maar kan er weinig van terug zien. State en lifecycle nog niet echt verwerkt dus kan ik niet naar vragen. Werk argumenten voor framework."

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

The code I used:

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
    }
```

### Information

## Reused bar component
