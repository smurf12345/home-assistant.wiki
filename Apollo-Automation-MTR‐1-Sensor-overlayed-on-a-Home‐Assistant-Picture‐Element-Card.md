<h1>Apollo MTR-1 Sensor Overlay on a Home-Assistant Picture-Element Card</h1>
<p>Based on the <a href="https://wiki.apolloautomation.com/books/mtr-1-ImK/page/zone-configuration-using-hlkradartool-app">Apollo Automation Wiki document</a></p>
<img width="200" alt="image" src="https://github.com/user-attachments/assets/dab6f451-cb78-4b32-968a-cc89df338451">
<img width="200" alt="image" src="https://github.com/user-attachments/assets/b867ca6d-5f07-4c21-bcaa-1d25ae49ee59">

## Hardware Sensor
<li><a href="https://https://apolloautomation.com/products/mtr-1">Apollo Automation MTR-1 Multi-Target Radar Multisensor For Home Assistant (ld2450)<a></li>



<h2>Using Custom Cards</h2>
<ul>
  <li><b>Plotly Graph</b>: <a href="https://github.com/dbuezas/lovelace-plotly-graph-card">GitHub - lovelace-plotly-graph-card</a></li>
  <li><b>Card-mod 3</b>: <a href="https://github.com/thomasloven/lovelace-card-mod">GitHub - lovelace-card-mod</a> - This will enable you to remove the box-shadow that is around the whole chart.</li>
</ul>

<h2>Full Code</h2>
<p><a href="https://github.com/smurf12345/home-assistant/blob/main/MTR-1.yaml">Full code available on GitHub</a></p>
Note: Code modified to show feet instead of meters

<h2>Subset of Main Code</h2>
<p>This subset highlights the changes needed to overlay on a picture element card:</p>
<ul>
  <li>Use <code>left</code>, <code>top</code>, <code>transform</code>, <code>rotate</code>, <code>scale</code> to orient your Plotly-graph chart based on the positioning of your MTR-1 sensor in the room. In this example, the sensor is in the bottom right corner of the room.</li>
  <li>Use the custom <code>card_mod</code> to remove the box-shadow that surrounds the whole Plotly graph.</li>
  <li>To make the chart background and grid transparent, set the <code>bgcolor</code> to transparent by setting the <code>rgba</code> to 0 in the last position.</li>
  <li>Change the <code>height</code> to match your floorplan and size.</li>
  <li>Set <code>showlegend</code> to false.</li>
  <li>Change margin to zero.</li>
  <li>Add <code>gridcolor</code> and <code>zerolinecolor</code> to <code>xaxis</code> and <code>yaxis</code> so you can set transparency to 0.
    <ul>
      <li>If your target/zones are on the opposite side you expect, flip the x-axis <code>range</code> with negative numbers first.</li>
    </ul>
  </li>
  <li>For each entity target, add <code>color</code> to control color and transparency.</li>
  <li>For each entity zone, add <code>fillcolor</code> and <code>line color</code> to control the color and transparency of the zone box.</li>
  <li>For the coverage entity, add <code>fillcolor</code> and <code>line color</code> to control color and transparency of the mmWave sensor coverage area.</li>
</ul>

```
elements:
  - type: custom:plotly-graph
    style:
      left: 76%
      top: 60%
      transform: rotate(135deg) scale(2)
      transform-origin: center
    card_mod:
      style: |
        ha-card {
          box-shadow: none;
        }
    layout:
      paper_bgcolor: rgba(0, 0, 0, 0.0)
      plot_bgcolor: rgba(100, 0, 0, 0.0)
      height: 100
      margin:
        l: 0
        r: 0
        t: 0
        b: 0
      showlegend: false
      xaxis:
        gridcolor: RGBA(200,200,200,0)
        zerolinecolor: RGBA(200,200,200,0)
        range:
          - -13.12336
          - 13.12336
      yaxis:
        gridcolor: RGBA(200,200,200,0)
        zerolinecolor: RGBA(200,200,200,0)
    entities:
      - entity: ''
        name: Target1
        marker:
          size: 6
        line:
          shape: spline
          width: 5
          color: rgba(255, 0, 0, .5)
      - entity: ''
        name: Zone1
        mode: lines
        fill: toself
        fillcolor: RGBA(20,200,0,0.1)
        line:
          color: RGBA(20,200,0,0.3)
          shape: line
          width: 2

      - entity: ''
        name: Zone2
        mode: lines
        fill: toself
        fillcolor: RGBA(200,0,255,0.03)
        line:
          color: RGBA(200,0,255,0.1)
          shape: line
          width: 1

      - entity: ''
        name: Zone3
        mode: lines
        fill: toself
        fillcolor: RGBA(200,120,55,0.00)
        line:
          color: RGBA(200,120,55,0.0)
          shape: line
          width: 2
          
      - entity: ''
        name: Coverage
        mode: lines
        fill: tonexty
        fillcolor: rgba(168, 216, 234, 0.0)
        line:
          color: RGBA(200,120,55,0.0)
          shape: line
          width: 1
          dash: dot
          
      - entity: ''
        name: Coverage
        mode: lines
        fill: tonexty
        fillcolor: rgba(168, 216, 234, 0.0)
        line:
          color: RGBA(200,120,55,0)
          shape: line
          width: 1
          dash: dot
```
<h2>Work In Progress</h2>
* I would like to figure out how to remove the target if it is at zero position.  Meaning nothing detected, don't show dot.