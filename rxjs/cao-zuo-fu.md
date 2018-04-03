#### 事件操作符;

```
var input = Rx.Observable.fromEvent(document.querySelector('input'), 'input')
```

#### delay: 延迟操作符;

```
input.delay(200)
     .map(event => event.target.value);
```



