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

###### debounceTime: 停止输入后200ms方能通过最新的那个事件;

```
input.debounceTime(200)
```

###### take: 在3次事件后停止事件流;

```
input.take(3)
```

###### takeUntil: 直到其他 observable 触发事件才停止事件流

```
var btn = Rx.Observable.fromEevnt(document.querySelector('button'), 'click')
input.takeUntil(btn)
     .map(event => event.target.value)
     .subscrible(value => { console.log(value)})
```



