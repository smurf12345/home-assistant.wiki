<h1>Apollo MTR-1 Sensor Overlay on a Home-Assistant Picture-Element Card</h1>
<p>Based on the <a href="https://wiki.apolloautomation.com/books/mtr-1-ImK/page/zone-configuration-using-hlkradartool-app">Apollo Automation Wiki document</a></p>
<img width="400" alt="image" src="https://github.com/user-attachments/assets/8d52fc9a-c1a8-4ea0-8a8f-91593af90f98">


## Hardware Sensor
<a href="https://apolloautomation.com/products/mtr-1">Apollo Automation MTR-1 Multi-Target Radar Multisensor For Home Assistant (ld2450)<a>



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

## Automation in Node-Red
Example Node-Red flow to turn on the light based on MTR-1 Zone-3 All Target Count (covers the whole room) is greater than 0 (someone is in the room).  Then turn it off after 2 minutes when nobody is in the room.

<img width="713" alt="image" src="https://github.com/user-attachments/assets/8123b5ca-36ac-422c-8870-6da0d51d8cde">

```
[{"id":"0db347b30e802bad","type":"group","z":"344447c7.fee998","name":"Office","style":{"fill":"#d1d1d1","fill-opacity":"0.48","label":true},"nodes":["066d411f99657669","52bffb74d6960e1a","30332787403b73a5","9ee35e6aed78571b","8bb90582be382375","ce1f0a9fb08b8f1c","18b9d1c0175fb9d4","2197f0df64a644ea","7f35a20c08addf68","f0fa095bf4e3d8f9","e237f08559303f05","51e1d67fc33f5e04","83469b8d9f525be9"],"x":49,"y":5079,"w":1337,"h":302},{"id":"066d411f99657669","type":"api-call-service","z":"344447c7.fee998","g":"0db347b30e802bad","name":"Office Light On","server":"a46eaf27.a7ae7","version":5,"debugenabled":false,"domain":"light","service":"turn_on","areaId":[],"deviceId":[],"entityId":["light.office_smartswitch_light"],"data":"{\t   \"transition\":\"1\",\t   \"brightness_pct\":\"50\"\t}","dataType":"jsonata","mergeContext":"","mustacheAltTags":false,"outputProperties":[],"queue":"none","x":1280,"y":5120,"wires":[[]]},{"id":"52bffb74d6960e1a","type":"trigger-state","z":"344447c7.fee998","g":"0db347b30e802bad","name":"Office Occupancy","server":"a46eaf27.a7ae7","version":4,"inputs":0,"outputs":4,"exposeAsEntityConfig":"","entityId":"sensor.apollo_mtr_1_ce6a28_zone_3_all_target_count","entityIdType":"exact","debugEnabled":false,"constraints":[{"targetType":"entity_id","targetValue":"input_boolean.office_presence_auto_mode","propertyType":"current_state","propertyValue":"new_state.state","comparatorType":"is","comparatorValueDatatype":"str","comparatorValue":"on"}],"customOutputs":[{"messageType":"payload","messageValue":"\"STOP\"","messageValueType":"json","comparatorPropertyType":"current_state","comparatorPropertyValue":"new_state.state","comparatorType":">","comparatorValue":"0","comparatorValueDataType":"num"},{"messageType":"default","messageValue":"","messageValueType":"json","comparatorPropertyType":"current_state","comparatorPropertyValue":"new_state.state","comparatorType":"is","comparatorValue":"0","comparatorValueDataType":"num"}],"outputInitially":false,"stateType":"num","enableInput":false,"exposeToHomeAssistant":false,"haConfig":[{"property":"name","value":""},{"property":"icon","value":""}],"x":155,"y":5207,"wires":[[],[],["2197f0df64a644ea","51e1d67fc33f5e04","9ee35e6aed78571b"],["2197f0df64a644ea","51e1d67fc33f5e04"]]},{"id":"30332787403b73a5","type":"api-call-service","z":"344447c7.fee998","g":"0db347b30e802bad","name":"Office Light Off","server":"a46eaf27.a7ae7","version":5,"debugenabled":false,"domain":"light","service":"turn_off","areaId":[],"deviceId":[],"entityId":["light.office","light.office_smartswitch_light"],"data":"{\t   \"transition\":\"7\"}","dataType":"jsonata","mergeContext":"","mustacheAltTags":false,"outputProperties":[],"queue":"none","x":1280,"y":5240,"wires":[[]]},{"id":"9ee35e6aed78571b","type":"time-range-switch","z":"344447c7.fee998","g":"0db347b30e802bad","name":"","lat":"41.79886","lon":"-88.40806","startTime":"goldenHour","endTime":"goldenHourEnd","startOffset":"","endOffset":"","x":595,"y":5127,"wires":[["ce1f0a9fb08b8f1c"],["18b9d1c0175fb9d4"]]},{"id":"8bb90582be382375","type":"api-current-state","z":"344447c7.fee998","g":"0db347b30e802bad","name":"Check Light","server":"a46eaf27.a7ae7","version":3,"outputs":2,"halt_if":"on","halt_if_type":"str","halt_if_compare":"is","entity_id":"light.office","state_type":"str","blockInputOverrides":false,"outputProperties":[{"property":"payload","propertyType":"msg","value":"","valueType":"entityState"},{"property":"data","propertyType":"msg","value":"","valueType":"entity"}],"for":"0","forType":"num","forUnits":"minutes","override_topic":false,"state_location":"payload","override_payload":"msg","entity_location":"data","override_data":"msg","x":850,"y":5240,"wires":[["30332787403b73a5"],[]]},{"id":"ce1f0a9fb08b8f1c","type":"api-current-state","z":"344447c7.fee998","g":"0db347b30e802bad","name":"Check Light","server":"a46eaf27.a7ae7","version":3,"outputs":2,"halt_if":"off","halt_if_type":"str","halt_if_compare":"is","entity_id":"light.office","state_type":"str","blockInputOverrides":false,"outputProperties":[{"property":"payload","propertyType":"msg","value":"","valueType":"entityState"},{"property":"data","propertyType":"msg","value":"","valueType":"entity"}],"for":"0","forType":"num","forUnits":"minutes","override_topic":false,"state_location":"payload","override_payload":"msg","entity_location":"data","override_data":"msg","x":1050,"y":5120,"wires":[["066d411f99657669"],[]]},{"id":"18b9d1c0175fb9d4","type":"api-current-state","z":"344447c7.fee998","g":"0db347b30e802bad","name":"Office Lux","server":"a46eaf27.a7ae7","version":3,"outputs":2,"halt_if":"25","halt_if_type":"num","halt_if_compare":"lt","entity_id":"sensor.apollo_mtr_1_ce6a28_ltr390_light","state_type":"num","blockInputOverrides":false,"outputProperties":[{"property":"payload","propertyType":"msg","value":"","valueType":"entityState"},{"property":"data","propertyType":"msg","value":"","valueType":"entity"}],"for":"0","forType":"num","forUnits":"minutes","override_topic":false,"state_location":"payload","override_payload":"msg","entity_location":"data","override_data":"msg","x":835,"y":5147,"wires":[["f0fa095bf4e3d8f9"],[]]},{"id":"2197f0df64a644ea","type":"stoptimer3","z":"344447c7.fee998","g":"0db347b30e802bad","duration":"2","durationType":"num","units":"Minute","payloadtype":"num","payloadval":"0","name":"","x":560,"y":5240,"wires":[["8bb90582be382375"],[]]},{"id":"7f35a20c08addf68","type":"api-call-service","z":"344447c7.fee998","g":"0db347b30e802bad","name":"Office Fan","server":"a46eaf27.a7ae7","version":5,"debugenabled":false,"domain":"fan","service":"toggle","areaId":[],"deviceId":[],"entityId":["office.fan"],"data":"","dataType":"jsonata","mergeContext":"","mustacheAltTags":false,"outputProperties":[],"queue":"none","x":1270,"y":5340,"wires":[[]]},{"id":"f0fa095bf4e3d8f9","type":"api-current-state","z":"344447c7.fee998","g":"0db347b30e802bad","name":"Check Light","server":"a46eaf27.a7ae7","version":3,"outputs":2,"halt_if":"off","halt_if_type":"str","halt_if_compare":"is","entity_id":"light.office","state_type":"str","blockInputOverrides":false,"outputProperties":[{"property":"payload","propertyType":"msg","value":"","valueType":"entityState"},{"property":"data","propertyType":"msg","value":"","valueType":"entity"}],"for":"0","forType":"num","forUnits":"minutes","override_topic":false,"state_location":"payload","override_payload":"msg","entity_location":"data","override_data":"msg","x":1050,"y":5180,"wires":[["e237f08559303f05"],[]]},{"id":"e237f08559303f05","type":"api-call-service","z":"344447c7.fee998","g":"0db347b30e802bad","name":"Office Light On","server":"a46eaf27.a7ae7","version":5,"debugenabled":false,"domain":"light","service":"turn_on","areaId":[],"deviceId":[],"entityId":["light.office_smartswitch_light"],"data":"{\t   \"transition\":\"10\",\t   \"brightness_pct\":\"50\"\t}","dataType":"jsonata","mergeContext":"","mustacheAltTags":false,"outputProperties":[],"queue":"none","x":1280,"y":5180,"wires":[[]]},{"id":"51e1d67fc33f5e04","type":"stoptimer3","z":"344447c7.fee998","g":"0db347b30e802bad","duration":"30","durationType":"num","units":"Minute","payloadtype":"num","payloadval":"0","name":"","x":560,"y":5340,"wires":[["83469b8d9f525be9"],[]]},{"id":"83469b8d9f525be9","type":"api-current-state","z":"344447c7.fee998","g":"0db347b30e802bad","name":"Check Light","server":"a46eaf27.a7ae7","version":3,"outputs":2,"halt_if":"on","halt_if_type":"str","halt_if_compare":"is","entity_id":"fan.office","state_type":"str","blockInputOverrides":false,"outputProperties":[{"property":"payload","propertyType":"msg","value":"","valueType":"entityState"},{"property":"data","propertyType":"msg","value":"","valueType":"entity"}],"for":"0","forType":"num","forUnits":"minutes","override_topic":false,"state_location":"payload","override_payload":"msg","entity_location":"data","override_data":"msg","x":850,"y":5340,"wires":[["7f35a20c08addf68"],[]]},{"id":"a46eaf27.a7ae7","type":"server","name":"Home Assistant","version":5,"addon":true,"rejectUnauthorizedCerts":true,"ha_boolean":"y|yes|true|on|home|open","connectionDelay":true,"cacheJson":true,"heartbeat":false,"heartbeatInterval":30,"areaSelector":"friendlyName","deviceSelector":"friendlyName","entitySelector":"friendlyName","statusSeparator":"at: ","statusYear":"hidden","statusMonth":"short","statusDay":"numeric","statusHourCycle":"h23","statusTimeFormat":"h:m","enableGlobalContextStore":true}]
```