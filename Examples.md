Working examples from blurbs listed below are currently located in [the examples branch](https://github.com/serenity-r/phosphor/tree/examples).

# SplitPanel

Creates non-tabbed panels that can be resized and can be oriented vertically or horizontally.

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

// Here is how you specify relative sizes for panels
vsplit.setRelativeSizes([0.25, 0.75]);
```