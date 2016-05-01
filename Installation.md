irin-lang interpreter is available via NPM you can download by
```
npm install --save irin-lang
```

and available on Bower too. you can download by
```
bower install --save irin-lang
```

Don't worry if you isn't use both NPM and Bower. you can directly download from [Github Repo Release](https://github.com/pureexe/irin-lang/releases)

by using Node.js or CommonJS
``` javascript
var Irin = require("irin-lang")
```

by using normal browser
``` html
<script src="path/to/irin-lang.min.js"></script>
```

then you must check for make sure everything work correctly. by create file `hello.irin`
```
hello
  Hello world!
```  
and write this javascript to run `hello.irin` with input `hello`
```  javascript
var bot = new Irin("hello.irin",function(err){
  if(err){
    throw err;
  }
  console.log(bot.reply("hello"));
});
```  
if everything work fine. you should see `Hello world!` from console.