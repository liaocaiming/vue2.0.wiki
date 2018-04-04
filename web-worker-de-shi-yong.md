###### web worker的使用; 线程与主线程之间用postMessage 和 onmessage 进行数据交换;

```
var worker = new Worker('index.js');
worker.addEventListener('message', function (e) {
   console.log(e.data) // 1, 2, 3, 4 ...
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
    console.log(e.data) // 111
}
```



