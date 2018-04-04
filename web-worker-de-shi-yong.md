###### web worker的使用;

```
var worker = new Worker('index.js');
worker.addEventListener('message', function (e) {
   console.log(e.data)
})

worker.postMessage(111)


// index.js

var i = 0;

function timedCount() {
    i = i + 1;
    postMessage(i);
    setTimeout(timedCount, 5000);
}

timedCount();

onmessage = function (e) {
    console.log(e.data)
}
```



