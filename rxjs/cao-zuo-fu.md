#### 事件操作符;

```
var input = Rx.Observable.fromEvent(document.querySelector('input'), 'input')
```

###### delay: 延迟事件;

```
input.delay(200)
     .map(event => event.target.value);
     .subscrible(value => { console.log(value)})
```

###### throttleTime: 只能通过一个事件

```
input.throttleTime(200) // 200ms 只做一件事情
     .map(event => event.target.value)
     .subscrible(value => { console.log(value)})
```



