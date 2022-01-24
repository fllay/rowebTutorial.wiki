## Basic Blockly
This example will show how to use Blockly python in html code. Blockly library is in this [link](https://github.com/google/blockly). We start with the server. We add two new endpoints to the server, `/blck` and `/run`.
```
@app.route('/blck')
def blck():
   return render_template('blck.html')

@app.route('/run', methods=['GET', 'POST'])
def run_python():
    content_type = request.headers.get('Content-Type')
    if (content_type == 'application/json'):
        json = request.json
        print(json["code"])
        return make_response(jsonify(status="OK"), 200)
    else:
        return 'Content-Type not supported!'
```
Complete code is given below.
```
#!/usr/bin/env python
from flask import Flask, request, render_template, jsonify, make_response
from flask import send_from_directory
import subprocess 
import os
import os.path
from flask_cors import CORS, cross_origin

template_dir = os.path.abspath('../html')
STATIC_DIR = os.path.abspath('../html/static')
print(STATIC_DIR)
app = Flask(__name__, template_folder=template_dir, static_folder=STATIC_DIR)
cors = CORS(app)
@app.route("/static/<path:path>")
def static_dir(path):
   print(path)
   return send_from_directory("static", path)

@app.route('/<path:path>')
def static_file(path):
   return app.send_static_file(path)

@app.route('/')
def home():
   return render_template('index.html')

@app.route('/blck')
def blck():
   return render_template('blck.html')

@app.route('/run', methods=['GET', 'POST'])
def run_python():
    content_type = request.headers.get('Content-Type')
    if (content_type == 'application/json'):
        json = request.json
        print(json["code"])
        return make_response(jsonify(status="OK"), 200)
    else:
        return 'Content-Type not supported!'

if __name__ == '__main__':
   app.run(host='0.0.0.0', port="9112")
```


In this example, we need to create a new html file `blck.html` to server as blockly web app.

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
    </script>
  </body>
</html>
```

This `<xml id="toolbox" style="display: none">` section contains all blocky toolbox. Blockly can be inserted into web app by 
```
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
```


## Execute python code
We need to save code to a python file and run this file. 

```
        save_path = '/home/pi/tutorial'
        name_of_file = "test1"
        completeName = os.path.join(save_path, name_of_file+".py")         
        file1 = open(completeName, "w")
        #toFile = raw_input(json["code"])
        file1.write(json["code"])
        file1.close()
        pp = subprocess.Popen(['python %s'%(completeName)],stdout = subprocess.PIPE,stderr = subprocess.PIPE,shell=True, preexec_fn=os.setsid)
        out = pp.communicate()[0]
        output = str(out)
        print(output)
```

The complete code is given by
```
@app.route('/run', methods=['GET', 'POST'])
def run_python():
    content_type = request.headers.get('Content-Type')
    global pp
    if (content_type == 'application/json'):
        json = request.json
        print(json["code"])
        save_path = '/home/pi/tutorial'
        name_of_file = "test1"
        completeName = os.path.join(save_path, name_of_file+".py")         
        file1 = open(completeName, "w")
        #toFile = raw_input(json["code"])
        file1.write(json["code"])
        file1.close()
        pp = subprocess.Popen(['python %s'%(completeName)],stdout = subprocess.PIPE,stderr = subprocess.PIPE,shell=True, preexec_fn=os.setsid)
        out = pp.communicate()[0]
        output = str(out)
        print(output)
        return make_response(jsonify(status="OK"), 200)
    else:
        return 'Content-Type not supported!'
```

The code will be save to `save_path` variable and the code can be executed by using python `subprocess`. The result of python code is shown below.

```
192.168.68.10 - - [24/Jan/2022 03:15:59] "GET /favicon.ico HTTP/1.1" 404 -
for count in range(10):
  print('hi hi')

hi hi
hi hi
hi hi
hi hi
hi hi
hi hi
hi hi
hi hi
hi hi
hi hi
```

It is generated from this block.

![](https://github.com/fllay/rowebTutorial/blob/main/images/Screen%20Shot%202565-01-24%20at%2010.37.41.png?raw=true)
## Terminate running python code
There is a small problem with this code. If the code has infinite loop, how can we stop this subprocess? We can add `stop` endpoint to our server

```
@app.route('/stop', methods=['GET', 'POST'])
def stop_python():
   os.killpg(os.getpgid(pp.pid),  signal.SIGTERM)
   return make_response(jsonify(status="OK"), 200)
```

The process will be terminated by using the process id. The javascript function to call this endpoint is 
```
      async function stop() {
        const json = JSON.stringify({});
        const res = await axios.post("stop", json, {
          headers: {
            "Content-Type": "application/json",
          },
        });

        console.log(res);
      }
```

Now we can test stop function using the following code which is just a infinite loop to print something

![](https://github.com/fllay/rowebTutorial/blob/main/images/Screen%20Shot%202565-01-24%20at%2011.24.13.png?raw=true)

We can now run and stop the program from the web interface. We can observe the results from debug console

```
blck:370 while True:
  print('aaaa')

blck:372 {"code":"while True:\n  print('aaaa')\n"}
blck:380 {data: {…}, status: 200, statusText: 'OK', headers: {…}, config: {…}, …}
```

We can also see the python code is running using command `ps -aux`. The result is shown below

```
pi       17406  0.0  0.0   1912   496 ?        Ss   04:25   0:00 /bin/sh -c python /home/pi/tutoria
pi       17407  100  0.1  13596  6384 ?        R    04:25   0:50 python /home/pi/tutorial/test1.py
root     17470  0.0  0.0   6508   420 ?        S    04:26   0:00 sleep 2s
pi       17471  0.0  0.0  12012  3076 pts/0    R+   04:26   0:00 ps -aux
```

Now we can click stop and see if this process is killed. It will be take a while to terminate the process. From the debug console we can see the response from server

```
blck:370 while True:
  print('aaaa')

blck:372 {"code":"while True:\n  print('aaaa')\n"}
blck:380 {data: {…}, status: 200, statusText: 'OK', headers: {…}, config: {…}, …}
blck:392 {data: {…}, status: 200, statusText: 'OK', headers: {…}, config: {…}, …}
```
Then we can check that the process is killed. 
```
root     17670 24.2  0.0      0     0 ?        S    04:28   0:01 [kworker/u12:3]
root     17678  0.0  0.0   6508   452 ?        S    04:28   0:00 sleep 2s
pi       17679  0.0  0.0  12012  3008 pts/0    R+   04:28   0:00 ps -aux
```

## Save Blockly workspace

The Blockly workspace can be save as XML file by using 
```
      async function save() {
        var xml = Blockly.Xml.workspaceToDom(demoWorkspace);
        console.log(xml);
      }
```
Once we get xml text, we can save it at server by adding `save` endpoint. 

```
@app.route('/save', methods=['GET', 'POST'])
def save_blockly():
    content_type = request.headers.get('Content-Type')
    global pp
    if (content_type == 'application/json'):
        json = request.json
        print(json["code"])
        save_path = '/home/pi/tutorial'
        name_of_file = "test1"
        completeName = os.path.join(save_path, name_of_file+".xml")         
        file1 = open(completeName, "w")
        file1.write(json["code"])
        file1.close()
        return make_response(jsonify(status="OK"), 200)
    else:
        return 'Content-Type not supported!'
```

In `save()` function, we need to modify in the following
```
      async function save() {
        var xml = Blockly.Xml.workspaceToDom(demoWorkspace);
        console.log(xml);
        const json = JSON.stringify({ code: (new XMLSerializer()).serializeToString(xml) });
        console.log(json);
        //const res = await axios.post("run", json);
        const res = await axios.post("save", json, {
          headers: {
            "Content-Type": "application/json",
          },
        });

        console.log(res);
      }
```

## Load blocky from XML file

Load endpoint


```
@app.route('/load', methods=['GET', 'POST'])
def load_blockly():
    content_type = request.headers.get('Content-Type')
    global pp
    if (content_type == 'application/json'):
        json = request.json
        save_path = '/home/pi/tutorial'
        name_of_file = "test1"
        completeName = os.path.join(save_path, name_of_file+".xml")         
        with open(completeName) as f:
           contents = f.read()
           print(contents)
        return make_response(jsonify(status="OK", code=contents), 200)
    else:
        return 'Content-Type not supported!'
```

Javascript code

```
      async function load() {
        const json = JSON.stringify({ });
        console.log(json);
        //const res = await axios.post("run", json);
        const res = await axios.post("load", json, {
          headers: {
            "Content-Type": "application/json",
          },
        });
        console.log(res.data.code)
        Blockly.mainWorkspace.clear();
        Blockly.Xml.domToWorkspace(Blockly.Xml.textToDom(res.data.code), Blockly.mainWorkspace);
        console.log(res);
      }
```





