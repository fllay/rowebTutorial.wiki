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

we add `<block type="rosinit"></block>` to our new category with our block name.


