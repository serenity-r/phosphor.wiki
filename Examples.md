Working examples from blurbs listed below are currently located in [the examples branch](https://github.com/serenity-r/phosphor/tree/examples).

# SplitPanel

Creates non-tabbed panels that can be resized and can be oriented vertically or horizontally.

**Example**: [example-splitpanel](https://github.com/serenity-r/phosphor/tree/examples/examples/example-splitpanel)

```ts
// Horizontal split panel (horizontal is default)
var hsplit = new SplitPanel();
hsplit.id = 'hsplit';

// Vertical split panel
var vsplit = new SplitPanel({orientation: 'vertical'});
vsplit.id = 'vsplit';

// Create ContentWidgets (right now, uses predefined function)
var r1 = new ContentWidget('Red');
var b1 = new ContentWidget('Blue');
var g1 = new ContentWidget('Green');

// Add widgets in appropriate places - this can be done in any order
vsplit.addWidget(b1);
vsplit.addWidget(g1);
hsplit.addWidget(r1);
hsplit.addWidget(vsplit);

// Here is how you specify relative sizes for widgets within a panel
vsplit.setRelativeSizes([0.25, 0.75]);
```

# BoxPanel

Creates non-tabbed panels that **cannot** be resized.  They can be oriented vertically or horizontally, as with split panels above.

**Example**: [example-boxpanel](https://github.com/serenity-r/phosphor/tree/examples/examples/example-boxpanel)

```ts
// Horizontal box panel
var hbox = new BoxPanel({direction: 'left-to-right'});
hbox.id = 'hbox';

// Vertical box panel
var vbox = new BoxPanel({direction: 'top-to-bottom'});
vbox.id = 'vbox';

// Create ContentWidgets (right now, uses predefined function)
var r1 = new ContentWidget('Red');
var b1 = new ContentWidget('Blue');
var g1 = new ContentWidget('Green');

// Add widgets in appropriate places - this can be done in any order
vbox.addWidget(b1);
vbox.addWidget(g1);
hbox.addWidget(r1);
hbox.addWidget(vbox);

// Here is how you specify relative sizes for widgets within a panel
BoxPanel.setStretch(b1, 1);
BoxPanel.setStretch(g1, 3);
```