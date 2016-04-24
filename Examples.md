# Use job from external script
## Unix
```javascript
var exec = require('child_process').exec;
var cmd = 'exec node /path/to/RTwitterBot/job.js timeline "rancoud"';

exec(cmd, function(error, stdout, stderr) {
  console.log(stdout);
});
```
## Windows
```javascript
var exec = require('child_process').exec;
var cmd = 'node /path/to/RTwitterBot/job.js timeline "rancoud"';

exec(cmd, function(error, stdout, stderr) {
  console.log(stdout);
});
```