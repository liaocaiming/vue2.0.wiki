###### web worker的使用;

```
var worker = new Worker('index.js');
        worker.addEventListener('message', function (e) {
            console.log(e.data)
        })

        worker.postMessage(111)
```



