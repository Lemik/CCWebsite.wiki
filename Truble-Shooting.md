Error on npm start - Unexpected token Import (#78)

I faced the same issue reported above but the suggested solution didn't work for me.
Anyhow, I find a solution. Basically, there are two steps that need to be reviewed:

I installed the following versions of babel packages instead:

"babel-cli": "^6.11.4",
"babel-preset-es2015": "^6.9.0",
"babel-preset-stage-2": "^6.11.0",
"babel-register": "^6.11.6",

I had to change the start statement within package.json:
"start": "babel-node tools/srcServer.js --presets es2015,stage-2"

