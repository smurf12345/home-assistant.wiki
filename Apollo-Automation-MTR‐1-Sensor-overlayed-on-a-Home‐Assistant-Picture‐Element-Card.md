# Apollo Automation MTR-1 Sensor overlayed on a Home-Assistant Picture-Element Card

<img width="200" alt="image" src="https://github.com/user-attachments/assets/dab6f451-cb78-4b32-968a-cc89df338451">

Based on Apollo Automation Wiki document: <a>https://wiki.apolloautomation.com/books/mtr-1-ImK/page/zone-configuration-using-hlkradartool-app</a>

**Using custom cards:**
  <li>Plotly Graph:  <a>https://github.com/dbuezas/lovelace-plotly-graph-card</a></li>
  <li>Card-mod 3:  <a>https://github.com/thomasloven/lovelace-card-mod</a> - This will enable you to remove the box-shadow that is around the whole chart</li>
<BR>

**Full code:** [https://github.com/smurf12345/home-assistant/blob/main/MTR-1.yaml](https://github.com/smurf12345/home-assistant/blob/main/MTR-1.yaml)
    
**Subset of main code below to highlight the changes needed to overlay on picture element card:**
<li>Use left, top, transform, rotate, scale to orientate your plotly-graph chart based on the positioning of your MTR-1 sensor in the room.  In this example, the sensor is in the right bottom corner of the room.</li>
<li>Use the custom card_mod to remove the box-shadow that surrounds the whole Plotly graph
<li>To make the chart background and grid transparent, set the bgcolor to transparent.  This can be done by setting the rgba to 0 in the last postion.
<li>Change the height to match your floorplan and size
<li>Set showlegend to false</li>
<li>Change margin to zero
<li>Add gridcolor and zerolinecolor to xaxis and yaxis so you can set transparency to 0
<li>For each entity target add color to control color and transparency</li>
<li>For each entity zone add fillcolor and line color to control color and transparency of zone box</li>
<li>For the coverage entity, add fillcolor and line color to control color and transparency of mmwave sensor coverage area </li>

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