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

# DockPanel

Creates tabbed panels that can be resized and moved throughout the dock.  This is a completely user-customizable layout.  

**Example**: [example-serenity](https://github.com/serenity-r/phosphor/tree/examples/examples/example-serenity)

*Note #1*: There is no built-in easy way to have multiple dock panels that only accept certain widgets.  May or may not want this functionality in the future.

*Note #2*: Specifying a layout is much more involved for dock panels, I imagine in large part because dock layouts are supposed to be user-customizable.  However, it is important to be able to specify a default/desired layout when the tabs represent parts of a web application.

*Note #3*: This example also restyles the tabs using CSS similar to [flexdashboard](https://rmarkdown.rstudio.com/flexdashboard/index.html).

*Note #4*: This example is the sandbox for [Serenity.Viz](https://github.com/serenity-r/serenity.viz).

```ts
var dock = new DockPanel();
dock.id = 'dock';

// Create ContentWidgets (right now, uses predefined function)
var r1 = new ContentWidget('Red');
var b1 = new ContentWidget('Blue');
var g1 = new ContentWidget('Green');
var y1 = new ContentWidget('Yellow');
var w1 = new ContentWidget('White');

var y2 = new ContentWidget('Yellow');
var y3 = new ContentWidget('Yellow');

// Add widgets in appropriate places - this can be done in any order
dock.addWidget(r1);
dock.addWidget(w1, {mode: 'split-right', ref: r1});
dock.addWidget(y1, {mode: 'split-bottom', ref: w1});
dock.addWidget(b1, {mode: 'split-bottom', ref: r1});
dock.addWidget(g1, {mode: 'split-right', ref: b1});
dock.addWidget(y2, {mode: 'tab-after', ref: y1});
dock.addWidget(y3, {mode: 'tab-after', ref: y2});

// Set layout: Here is how you specify relative sizes for widgets within a panel
var layout = dock.saveLayout();
console.log(layout);

var panels: DockLayout.AreaConfig[] = (layout.main as DockLayout.ISplitAreaConfig).children;
var sizes: number[] = (panels[0] as DockLayout.ISplitAreaConfig).sizes;
sizes[0] = 0.25;
sizes[1] = 0.75;

var sizes: number[] = (panels[1] as DockLayout.ISplitAreaConfig).sizes;
sizes[0] = 0.75;
sizes[1] = 0.25;

dock.restoreLayout(layout);
```

## Credits

- Resizing of widgets: [JoaoFelipe](https://github.com/JoaoFelipe) in [this GitHub issue](https://github.com/phosphorjs/phosphor/issues/311#issuecomment-329971166)