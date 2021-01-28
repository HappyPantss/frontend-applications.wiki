# Improvements for Frontend Data
## Improvements
* [Update function]()
* [Interaction]()
* [More information in wiki]()
* [Style]()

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
