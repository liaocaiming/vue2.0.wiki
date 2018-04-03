#### 事件操作符;

```
var input = Rx.Observable.fromEvent(document.querySelector('input'), 'input')
```

###### delay: 延迟事件;

```
input.delay(200)
     .map(event => event.target.value);
```



