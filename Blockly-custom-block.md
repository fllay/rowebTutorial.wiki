## Basic custom block
To create custom  blocks in Blocly, we need block definition and code generator. They can be generated from
[blockly developer tools](https://blockly-demo.appspot.com/static/demos/blockfactory/index.html)

![](https://github.com/fllay/rowebTutorial/blob/main/images/blockly_custom.png?raw=true)

Let make sure that we set Block definition to Javascript and Generator stub to Python. Then, we can start the first block.


![](https://github.com/fllay/rowebTutorial/blob/main/images/Screen%20Shot%202565-01-24%20at%2020.37.18.png?raw=true)
We can now copy _Block Definition_ in JavaScript. Please note that we name this block as `rosinit `


```
Blockly.Blocks['rosinit'] = {
  init: function() {
    this.appendDummyInput()
        .appendField("ROS node start");
    this.setPreviousStatement(true, null);
    this.setNextStatement(true, null);
    this.setColour(230);
 this.setTooltip("");
 this.setHelpUrl("");
  }
};
```

and _Generator stub_ 
```
Blockly.Python['rosinit'] = function(block) {
  // TODO: Assemble Python into code variable.
  var code = '...\n';
  return code;
};
```

for using the custom block in our code.

We can now insert new category to blocky toolbox by edit toolbox xml definition.

```
      <category name="ROS" colour="%{BKY_TEXTS_HUE}">

      </category>
```

and then, we add block definition and code generator stub to our javascript. Our new block can be added to Blockly toolbox by 
```
      <category name="ROS" colour="%{BKY_TEXTS_HUE}">
        <block type="rosinit"></block>
      </category>
```

we add `<block type="rosinit"></block>` to our new category with our block name. The complete is 

```
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8" />
    <title>Blockly Demo: Resizable Blockly (Part 2)</title>
    <script src="{{ url_for('static', filename='js/blockly_compressed.js') }}"></script>
    <script src="{{ url_for('static', filename='js/blocks_compressed.js') }}"></script>
    <script src="{{ url_for('static', filename='js/python_compressed.js') }}"></script>
    <script src="{{ url_for('static', filename='js/axios.min.js') }}"></script>
    <script src="{{ url_for('static', filename='js/msg/js/en.js') }}"></script>

    <style>
      html,
      body {
        height: 100%;
        margin: 0;
      }
      body {
        background-color: #fff;
        font-family: sans-serif;
        overflow: hidden;
      }
      h1 {
        font-weight: normal;
        font-size: 140%;
      }
      table {
        height: 100%;
        width: 100%;
      }
      #blocklyArea {
        height: 99%;
      }
    </style>
  </head>
  <body>
    <table>
      <tr>
        <button onclick="run()">Run</button>
        <button onclick="stop()">Stop</button>
        <button onclick="save()">Save</button>
        <button onclick="load()">Load</button>
      </tr>
      <tr>
        <td id="blocklyArea"></td>
      </tr>
    </table>

    <div id="blocklyDiv" style="position: absolute"></div>

    <xml id="toolbox" style="display: none">
      <category name="Logic" colour="%{BKY_LOGIC_HUE}">
        <block type="controls_if"></block>
        <block type="logic_compare"></block>
        <block type="logic_operation"></block>
        <block type="logic_negate"></block>
        <block type="logic_boolean"></block>
        <block type="logic_null"></block>
        <block type="logic_ternary"></block>
      </category>
      <category name="Loop" colour="%{BKY_LOOPS_HUE}">
        <block type="controls_repeat_ext">
          <value name="TIMES">
            <shadow type="math_number">
              <field name="NUM">10</field>
            </shadow>
          </value>
        </block>
        <block type="controls_whileUntil"></block>
        <block type="controls_for">
          <value name="FROM">
            <shadow type="math_number">
              <field name="NUM">1</field>
            </shadow>
          </value>
          <value name="TO">
            <shadow type="math_number">
              <field name="NUM">10</field>
            </shadow>
          </value>
          <value name="BY">
            <shadow type="math_number">
              <field name="NUM">1</field>
            </shadow>
          </value>
        </block>
        <block type="controls_forEach"></block>
        <block type="controls_flow_statements"></block>
      </category>
      <category name="Math" colour="%{BKY_MATH_HUE}">
        <block type="math_number">
          <field name="NUM">123</field>
        </block>
        <block type="math_arithmetic">
          <value name="A">
            <shadow type="math_number">
              <field name="NUM">1</field>
            </shadow>
          </value>
          <value name="B">
            <shadow type="math_number">
              <field name="NUM">1</field>
            </shadow>
          </value>
        </block>
        <block type="math_single">
          <value name="NUM">
            <shadow type="math_number">
              <field name="NUM">9</field>
            </shadow>
          </value>
        </block>
        <block type="math_trig">
          <value name="NUM">
            <shadow type="math_number">
              <field name="NUM">45</field>
            </shadow>
          </value>
        </block>
        <block type="math_constant"></block>
        <block type="math_number_property">
          <value name="NUMBER_TO_CHECK">
            <shadow type="math_number">
              <field name="NUM">0</field>
            </shadow>
          </value>
        </block>
        <block type="math_round">
          <value name="NUM">
            <shadow type="math_number">
              <field name="NUM">3.1</field>
            </shadow>
          </value>
        </block>
        <block type="math_on_list"></block>
        <block type="math_modulo">
          <value name="DIVIDEND">
            <shadow type="math_number">
              <field name="NUM">64</field>
            </shadow>
          </value>
          <value name="DIVISOR">
            <shadow type="math_number">
              <field name="NUM">10</field>
            </shadow>
          </value>
        </block>
        <block type="math_constrain">
          <value name="VALUE">
            <shadow type="math_number">
              <field name="NUM">50</field>
            </shadow>
          </value>
          <value name="LOW">
            <shadow type="math_number">
              <field name="NUM">1</field>
            </shadow>
          </value>
          <value name="HIGH">
            <shadow type="math_number">
              <field name="NUM">100</field>
            </shadow>
          </value>
        </block>
        <block type="math_random_int">
          <value name="FROM">
            <shadow type="math_number">
              <field name="NUM">1</field>
            </shadow>
          </value>
          <value name="TO">
            <shadow type="math_number">
              <field name="NUM">100</field>
            </shadow>
          </value>
        </block>
        <block type="math_random_float"></block>
        <block type="math_atan2">
          <value name="X">
            <shadow type="math_number">
              <field name="NUM">1</field>
            </shadow>
          </value>
          <value name="Y">
            <shadow type="math_number">
              <field name="NUM">1</field>
            </shadow>
          </value>
        </block>
      </category>
      <category name="Text" colour="%{BKY_TEXTS_HUE}">
        <block type="text"></block>
        <block type="text_join"></block>
        <block type="text_append">
          <value name="TEXT">
            <shadow type="text"></shadow>
          </value>
        </block>
        <block type="text_length">
          <value name="VALUE">
            <shadow type="text">
              <field name="TEXT">abc</field>
            </shadow>
          </value>
        </block>
        <block type="text_isEmpty">
          <value name="VALUE">
            <shadow type="text">
              <field name="TEXT"></field>
            </shadow>
          </value>
        </block>
        <block type="text_indexOf">
          <value name="VALUE">
            <block type="variables_get">
              <field name="VAR">{textVariable}</field>
            </block>
          </value>
          <value name="FIND">
            <shadow type="text">
              <field name="TEXT">abc</field>
            </shadow>
          </value>
        </block>
        <block type="text_charAt">
          <value name="VALUE">
            <block type="variables_get">
              <field name="VAR">{textVariable}</field>
            </block>
          </value>
        </block>
        <block type="text_getSubstring">
          <value name="STRING">
            <block type="variables_get">
              <field name="VAR">{textVariable}</field>
            </block>
          </value>
        </block>
        <block type="text_changeCase">
          <value name="TEXT">
            <shadow type="text">
              <field name="TEXT">abc</field>
            </shadow>
          </value>
        </block>
        <block type="text_trim">
          <value name="TEXT">
            <shadow type="text">
              <field name="TEXT">abc</field>
            </shadow>
          </value>
        </block>
        <block type="text_print">
          <value name="TEXT">
            <shadow type="text">
              <field name="TEXT">abc</field>
            </shadow>
          </value>
        </block>
        <block type="text_prompt_ext">
          <value name="TEXT">
            <shadow type="text">
              <field name="TEXT">abc</field>
            </shadow>
          </value>
        </block>
      </category>
      <category name="List" colour="%{BKY_LISTS_HUE}">
        <block type="lists_create_with">
          <mutation items="0"></mutation>
        </block>
        <block type="lists_create_with"></block>
        <block type="lists_repeat">
          <value name="NUM">
            <shadow type="math_number">
              <field name="NUM">5</field>
            </shadow>
          </value>
        </block>
        <block type="lists_length"></block>
        <block type="lists_isEmpty"></block>
        <block type="lists_indexOf">
          <value name="VALUE">
            <block type="variables_get">
              <field name="VAR">{listVariable}</field>
            </block>
          </value>
        </block>
        <block type="lists_getIndex">
          <value name="VALUE">
            <block type="variables_get">
              <field name="VAR">{listVariable}</field>
            </block>
          </value>
        </block>
        <block type="lists_setIndex">
          <value name="LIST">
            <block type="variables_get">
              <field name="VAR">{listVariable}</field>
            </block>
          </value>
        </block>
        <block type="lists_getSublist">
          <value name="LIST">
            <block type="variables_get">
              <field name="VAR">{listVariable}</field>
            </block>
          </value>
        </block>
        <block type="lists_split">
          <value name="DELIM">
            <shadow type="text">
              <field name="TEXT">,</field>
            </shadow>
          </value>
        </block>
        <block type="lists_sort"></block>
      </category>

      <sep></sep>
      <category
        name="Variables"
        colour="%{BKY_VARIABLES_HUE}"
        custom="VARIABLE"
      ></category>
      <category
        name="Functions"
        colour="%{BKY_PROCEDURES_HUE}"
        custom="PROCEDURE"
      ></category>
      <category name="ROS" colour="%{BKY_TEXTS_HUE}">
        <block type="rosinit"></block>
      </category>
    </xml>

    <script>
      var blocklyArea = document.getElementById("blocklyArea");
      var blocklyDiv = document.getElementById("blocklyDiv");
      var demoWorkspace = Blockly.inject(blocklyDiv, {
        media: "../../media/",
        toolbox: document.getElementById("toolbox"),
        zoom: {
          controls: true,
          wheel: true,
          startScale: 1.0,
          maxScale: 3,
          minScale: 0.3,
          scaleSpeed: 1.2,
          pinch: true,
        },
      });
      var onresize = function (e) {
        // Compute the absolute coordinates and dimensions of blocklyArea.
        var element = blocklyArea;
        var x = 0;
        var y = 0;
        do {
          x += element.offsetLeft;
          y += element.offsetTop;
          element = element.offsetParent;
        } while (element);
        // Position blocklyDiv over blocklyArea.
        blocklyDiv.style.left = x + "px";
        blocklyDiv.style.top = y + "px";
        blocklyDiv.style.width = blocklyArea.offsetWidth + "px";
        blocklyDiv.style.height = blocklyArea.offsetHeight + "px";
        Blockly.svgResize(demoWorkspace);
      };
      window.addEventListener("resize", onresize, false);
      onresize();
      Blockly.svgResize(demoWorkspace);

      async function run() {
        var code = Blockly.Python.workspaceToCode(demoWorkspace);
        console.log(code);
        const json = JSON.stringify({ code: code });
        console.log(json);
        //const res = await axios.post("run", json);
        const res = await axios.post("run", json, {
          headers: {
            "Content-Type": "application/json",
          },
        });

        console.log(res);
      }

      async function stop() {
        const json = JSON.stringify({});
        const res = await axios.post("stop", json, {
          headers: {
            "Content-Type": "application/json",
          },
        });

        console.log(res);
      }

      async function save() {
        var xml = Blockly.Xml.workspaceToDom(demoWorkspace);
        console.log(xml);
        const json = JSON.stringify({
          code: new XMLSerializer().serializeToString(xml),
        });
        console.log(json);
        //const res = await axios.post("run", json);
        const res = await axios.post("save", json, {
          headers: {
            "Content-Type": "application/json",
          },
        });

        console.log(res);
      }

      async function load() {
        const json = JSON.stringify({});
        console.log(json);
        //const res = await axios.post("run", json);
        const res = await axios.post("load", json, {
          headers: {
            "Content-Type": "application/json",
          },
        });
        console.log(res.data.code);
        Blockly.mainWorkspace.clear();
        Blockly.Xml.domToWorkspace(
          Blockly.Xml.textToDom(res.data.code),
          Blockly.mainWorkspace
        );
        console.log(res);
      }

      Blockly.Blocks["rosinit"] = {
        init: function () {
          this.appendDummyInput().appendField("ROS node start");
          this.setPreviousStatement(true, null);
          this.setNextStatement(true, null);
          this.setColour(230);
          this.setTooltip("");
          this.setHelpUrl("");
        },
      };

      Blockly.Python["rosinit"] = function (block) {
        // TODO: Assemble Python into code variable.
        var code = "...\n";
        return code;
      };
      
    </script>
  </body>
</html>
```

Let try to see our new block.

![](https://github.com/fllay/rowebTutorial/blob/main/images/Screen%20Shot%202565-01-24%20at%2020.45.35.png?raw=true)

If we click `Run` now, we will get an empty code since 
```
      Blockly.Python["rosinit"] = function (block) {
        // TODO: Assemble Python into code variable.
        var code = "...\n";
        return code;
      };
```
`var code` is empty. We need to fill this part for the python code.

Let us consider what we will put here. First let take a look at ROS node in python code.
```
#!/usr/bin/env python
# license removed for brevity
import rospy
from std_msgs.msg import String

def talker():
    pub = rospy.Publisher('chatter', String, queue_size=10)
    rospy.init_node('talker', anonymous=True)
    rate = rospy.Rate(10) # 10hz
    while not rospy.is_shutdown():
        hello_str = "hello world %s" % rospy.get_time()
        rospy.loginfo(hello_str)
        pub.publish(hello_str)
        rate.sleep()

if __name__ == '__main__':
    try:
        talker()
    except rospy.ROSInterruptException:
        pass
```

It can be seen that there are few things we can put in such as 
```
import rospy
from std_msgs.msg import String
```
and 
```
rospy.init_node('talker', anonymous=True)
```

We can then generate this code to start row node.

```
from geometry_msgs.msg import Twist
from std_msgs.msg import String
import rospy
import time
rospy.init_node('blocky_node', anonymous=True)
```

Let put this into our code generator stub

```
      Blockly.Python["rosinit"] = function (block) {
        // TODO: Assemble Python into code variable.
        var code =
          "from geometry_msgs.msg import Twist\nfrom std_msgs.msg import String\nimport rospy\nimport time\n";
        code = code + "rospy.init_node('blocky_node', anonymous=True)\n";
        return code;
      };
```

Now can can if the code is generate properly by inspect console output

```
from geometry_msgs.msg import Twist
from std_msgs.msg import String
import rospy
import time
rospy.init_node('blocky_node', anonymous=True)
```


The code will not run properly yet due to missing ros loop. We will use [blockly developer tools](https://blockly-demo.appspot.com/static/demos/blockfactory/index.html) to generate code for rose loop.

![](https://github.com/fllay/rowebTutorial/blob/main/images/Screen%20Shot%202565-01-24%20at%2021.59.40.png?raw=true)

Insert Javascript into our code.
Block definition
```
Blockly.Blocks['rosloop'] = {
  init: function() {
    this.appendDummyInput()
        .appendField("ROS LOOP");
    this.appendStatementInput("input")
        .setCheck(null);
    this.setPreviousStatement(true, null);
    this.setNextStatement(true, null);
    this.setColour(230);
 this.setTooltip("");
 this.setHelpUrl("");
  }
};
```
Generator stub
```
      Blockly.Python["rosloop"] = function (block) {
        var statements_input = Blockly.Python.statementToCode(block, "input");
        // TODO: Assemble Python into code variable.
        var code = "while not rospy.is_shutdown():\n";
        code = code + statements_input;
        return code;
      }; 
```


Next we need to put a ros sleep in the loop. Again using [blockly developer tools](https://blockly-demo.appspot.com/static/demos/blockfactory/index.html) to generate code for ros sleep.

![](https://github.com/fllay/rowebTutorial/blob/main/images/Screen%20Shot%202565-01-24%20at%2022.09.00.png?raw=true)

Block definition
```
      Blockly.Blocks["rossleep"] = {
        init: function () {
          this.appendDummyInput().appendField("ROS sleep");
          this.appendValueInput("time").setCheck(null);
          this.appendDummyInput().appendField("sec");
          this.setInputsInline(true);
          this.setPreviousStatement(true, null);
          this.setNextStatement(true, null);
          this.setColour(230);
          this.setTooltip("");
          this.setHelpUrl("");
        },
      };
```
Generator stub
```
      Blockly.Python["rossleep"] = function (block) {
        var value_time = Blockly.Python.valueToCode(
          block,
          "time",
          Blockly.Python.ORDER_ATOMIC
        );
        // TODO: Assemble Python into code variable.
        var code = "rospy.sleep(" + value_time + ")\n";
        return code;
      };
```

We can now test our code by using this blocks

![](https://github.com/fllay/rowebTutorial/blob/main/images/Screen%20Shot%202565-01-24%20at%2022.14.37.png?raw=true)

When we click `Run` and we can observer that the ros node is running by using `rosnode list`

```
pi@eru:~$ rosnode list
/agv_interface
/base_footprint_to_base_link
/base_footprint_to_imu_link
/base_link_to_laser
/blocky_node_6066_1643037485796
/ekf_localization
/interactive_marker_proxy
/laser_filter
/lino_base_node
/rosbridge_websocket
/rosio_1355_1642950715994
/rosout
/rosserial_lino
/rplidar_node
/tf2_web_republisher
```

When we click `Stop`, we can then check that the node is stop.

```
pi@eru:~$ rosnode list
/agv_interface
/base_footprint_to_base_link
/base_footprint_to_imu_link
/base_link_to_laser
/ekf_localization
/interactive_marker_proxy
/laser_filter
/lino_base_node
/rosbridge_websocket
/rosio_1355_1642950715994
/rosout
/rosserial_lino
/rplidar_node
/tf2_web_republisher
```
## Publisher block
We now investigate how to create publisher Block. First, let us consider python code for ros publisher.

```
#!/usr/bin/env python
# license removed for brevity
import rospy
from std_msgs.msg import String

def talker():
    pub = rospy.Publisher('chatter', String, queue_size=10)
    rospy.init_node('talker', anonymous=True)
    rate = rospy.Rate(10) # 10hz
    while not rospy.is_shutdown():
        hello_str = "hello world %s" % rospy.get_time()
        rospy.loginfo(hello_str)
        pub.publish(hello_str)
        rate.sleep()

if __name__ == '__main__':
    try:
        talker()
    except rospy.ROSInterruptException:
        pass
```

It can be seen that we need two lines of code.
```
pub = rospy.Publisher('chatter', String, queue_size=10)
```
```
pub.publish(hello_str)
```

Let start with publisher initialization.
![](https://github.com/fllay/rowebTutorial/blob/main/images/Screen%20Shot%202565-01-25%20at%2009.08.21.png?raw=true)
Block definition
```
Blockly.Blocks['publisher_init'] = {
  init: function() {
    this.appendDummyInput()
        .appendField("ROS Publisher Topic name:");
    this.appendValueInput("data")
        .setCheck(null);
    this.setInputsInline(true);
    this.setOutput(true, null);
    this.setColour(230);
 this.setTooltip("");
 this.setHelpUrl("");
  }
};
```
Generator stub
```
      Blockly.Python["publisher_init"] = function (block) {
        var value_data = Blockly.Python.valueToCode(
          block,
          "data",
          Blockly.Python.ORDER_ATOMIC
        );
        // TODO: Assemble Python into code variable.
        var code = "rospy.Publisher("+ value_data +", String, queue_size=10)\n";
        // TODO: Change ORDER_NONE to the correct strength.
        return [code, Blockly.Python.ORDER_NONE];
      };
```

Next a Block for publishing the topic.
![](https://github.com/fllay/rowebTutorial/blob/main/images/Screen%20Shot%202565-01-25%20at%2009.41.06.png?raw=true)
Block definition
```
Blockly.Blocks['publish'] = {
  init: function() {
    this.appendDummyInput()
        .appendField("ROS Publish: publisher");
    this.appendValueInput("pub")
        .setCheck(null);
    this.appendDummyInput()
        .appendField("data");
    this.appendValueInput("data")
        .setCheck(null);
    this.setInputsInline(true);
    this.setPreviousStatement(true, null);
    this.setNextStatement(true, null);
    this.setColour(230);
 this.setTooltip("");
 this.setHelpUrl("");
  }
};
```
Generator stub
```
      Blockly.Python["publish"] = function (block) {
        var value_pub = Blockly.Python.valueToCode(
          block,
          "pub",
          Blockly.Python.ORDER_ATOMIC
        );
        var value_data = Blockly.Python.valueToCode(
          block,
          "data",
          Blockly.Python.ORDER_ATOMIC
        );
        // TODO: Assemble Python into code variable.
        var code = value_pub + ".publish(" + value_data + ")\n";
        return code;
      };
```


We then create this code to test

![](https://github.com/fllay/rowebTutorial/blob/main/images/Screen%20Shot%202565-01-25%20at%2009.48.59.png?raw=true)

We can observe `chatter` topic

```
pi@eru:~$ rostopic list
/base_scan
/chatter
/client_count
/cmd_vel
/connected_clients
/diagnostics
/eru/visualization_marker
/imu/data
/imu/mag
/initialpose
```

and we can check the published value.

```
pi@eru:~$ rostopic echo /chatter
data: "HiHi"
---
data: "HiHi"
---
data: "HiHi"
---
data: "HiHi"
---
data: "HiHi"
---
data: "HiHi"
---
data: "HiHi"
---
data: "HiHi"
---

```
## Subscriber block


```
#!/usr/bin/env python
import rospy
from std_msgs.msg import String

def callback(data):
    rospy.loginfo(rospy.get_caller_id() + "I heard %s", data.data)
    
def listener():

    # In ROS, nodes are uniquely named. If two nodes with the same
    # name are launched, the previous one is kicked off. The
    # anonymous=True flag means that rospy will choose a unique
    # name for our 'listener' node so that multiple listeners can
    # run simultaneously.
    rospy.init_node('listener', anonymous=True)

    rospy.Subscriber("chatter", String, callback)

    # spin() simply keeps python from exiting until this node is stopped
    rospy.spin()

if __name__ == '__main__':
    listener()
```

We need only one line
```
rospy.Subscriber("chatter", String, callback)
```
and callback function

First we need ros subscribers initialization block
![](https://github.com/fllay/rowebTutorial/blob/main/images/Screen%20Shot%202565-01-25%20at%2010.48.10.png?raw=true)

Block definition
```
      Blockly.Blocks["subscriber_init"] = {
        init: function () {
          this.appendDummyInput().appendField("ROS Subscriber: topic");
          this.appendValueInput("topic").setCheck(null);
          this.appendDummyInput()
            .appendField("callback name")
            .appendField(new Blockly.FieldTextInput("callback"), "callback");
          this.setInputsInline(true);
          this.setPreviousStatement(true, null);
          this.setNextStatement(true, null);
          this.setColour(230);
          this.setTooltip("");
          this.setHelpUrl("");
        },
      };
```
Generator stub
```
      Blockly.Python["subscriber_init"] = function (block) {
        var value_topic = Blockly.Python.valueToCode(
          block,
          "topic",
          Blockly.Python.ORDER_ATOMIC
        );
        var text_callback = block.getFieldValue("callback");
        // TODO: Assemble Python into code variable.
        var code =
          "rospy.Subscriber(" +
          value_topic +
          ", String, " +
          text_callback +
          ")\n";
        return code;
      };
```

We will need a helper to extract . notation from variable. We can build the following block

![](https://github.com/fllay/rowebTutorial/blob/main/images/Screen%20Shot%202565-01-25%20at%2011.28.19.png?raw=true)

Block definition
```
      Blockly.Blocks["dot_extractor"] = {
        init: function () {
          this.appendDummyInput().appendField("var name");
          this.appendValueInput("NAME").setCheck(null);
          this.appendDummyInput().appendField(".");
          this.appendDummyInput().appendField(
            new Blockly.FieldTextInput("default"),
            "NAME"
          );
          this.setInputsInline(true);
          this.setOutput(true, null);
          this.setColour(230);
          this.setTooltip("");
          this.setHelpUrl("");
        },
      };
```
Generator stub
```
      Blockly.Python["dot_extractor"] = function (block) {
        var value_name = Blockly.Python.valueToCode(
          block,
          "NAME",
          Blockly.Python.ORDER_ATOMIC
        );
        var text_name = block.getFieldValue("NAME");
        // TODO: Assemble Python into code variable.
        var code = value_name + "." + text_name;
        // TODO: Change ORDER_NONE to the correct strength.
        return [code, Blockly.Python.ORDER_NONE];
      };
```

To test the following code.
![](https://github.com/fllay/rowebTutorial/blob/main/images/Screen%20Shot%202565-01-25%20at%2011.29.08.png?raw=true)

and run `pub.py` in `scripts` directory to publish 'chatter' topic every 1 second.

```
pi@eru:~/tutorial/scripts$ ./pub.py 
[INFO] [1643085382.739275]: hello world 1643085382.72
[INFO] [1643085383.724436]: hello world 1643085383.72
[INFO] [1643085384.723377]: hello world 1643085384.72
[INFO] [1643085385.724439]: hello world 1643085385.72
[INFO] [1643085386.724592]: hello world 1643085386.72
[INFO] [1643085387.723837]: hello world 1643085387.72
[INFO] [1643085388.724599]: hello world 1643085388.72
[INFO] [1643085389.724326]: hello world 1643085389.72
[INFO] [1643085390.724257]: hello world 1643085390.72
```


The results will be seen after we stop the program.

```
data = None

# Describe this function...
def callback(data):
  print(data.data)


from geometry_msgs.msg import Twist
from std_msgs.msg import String
import rospy
import time
rospy.init_node('blocky_node', anonymous=True)
rospy.Subscriber('chatter', String, callback)
while not rospy.is_shutdown():
  rospy.sleep(1)

192.168.68.10 - - [25/Jan/2022 04:37:54] "POST /stop HTTP/1.1" 200 -
hello world 1643085472.38
hello world 1643085473.38

192.168.68.10 - - [25/Jan/2022 04:37:54] "POST /run HTTP/1.1" 200 -
```
