To create custom  blocks in Blocly, we need block definition and code generator. They can be generated from
[blockly developer tools](https://blockly-demo.appspot.com/static/demos/blockfactory/index.html)

![](https://github.com/fllay/rowebTutorial/blob/main/images/blockly_custom.png?raw=true)

Let make sure that we set Block definition to Javascript and Generator stub to Python. Then, we can start the first block.


![](https://github.com/fllay/rowebTutorial/blob/main/images/Screen%20Shot%202565-01-24%20at%2020.15.46.png?raw=true)
We can now copy _Block Definition_ in JavaScript


```
Blockly.Blocks['block_type'] = {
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
Blockly.Python['block_type'] = function(block) {
  // TODO: Assemble Python into code variable.
  var code = '...\n';
  return code;
};
```

for using the custom block in our code.


