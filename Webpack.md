Here is configuration of [Webpack](https://webpack.js.org/) that can be use to bundle dependencies.

First you need to install dependencies (of course you need first node and npm installed and run npm init to initialize your app):

```bash
npm install --save-dev webpack css-loader style-loader expose-loader
```

Then create **webpack.config.js** with this content (tested in **webpack 4.30.0**).

```javascript
const path = require('path');
module.exports = {
    mode: "production",
    entry: "./index.js",
    output: {
        filename: "bundle.js",
        path: path.resolve(__dirname)
    },
    module: {
        rules: [
            {
                test: () => true, // disable tree shaking for all file, we want whole libraries
                sideEffects: true
            },
            {
                test: /\.css$/,
                use: ['style-loader', 'css-loader']
            }
        ]
    }
};
```

Then you install your packages using npm and you can import them from your index.js include css files:

```javascript
require('expose-loader?CodeMirror!codemirror/lib/codemirror');
require('expose-loader?jQuery!jquery');
require('jquery.terminal');
require('jquery.splitter');
require('expose-loader?Prism!prismjs');
require('prismjs/components/prism-scheme.min');
require('prismjs/themes/prism-coy.css');
require('jquery.terminal/js/prism');
require('expose-loader?git!isomorphic-git');
require('expose-loader?LightningFS!../../lightning-fs');
require('jquery.terminal/css/jquery.terminal.min.css');
require("codemirror/lib/codemirror.css");
require('codemirror/mode/scheme/scheme');
require("codemirror/addon/edit/matchbrackets");
require("codemirror/mode/css/css");
require("codemirror/theme/twilight.css");
require('codemirror/mode/css/css');
```

with `expose-loader` you make sure that the name is accessible from LIPS as global variable. Then you include your bundle.js as script tag (you can also include LIPS itself - not tested):

```html
<script src="bundle.js"></script>
```

and inside your LIPS file you can use those libraries.