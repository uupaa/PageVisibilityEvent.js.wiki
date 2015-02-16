## API

```js
function PageVisibilityEvent() { // @desc PageVisibility event dispatcher.
}

PageVisibilityEvent["on"]       = PageVisibilityEvent_on;       // PageVisibilityEvent.on(callback:Function):void
PageVisibilityEvent["off"]      = PageVisibilityEvent_off;      // PageVisibilityEvent.off(callback:Function):void
PageVisibilityEvent["clear"]    = PageVisibilityEvent_clear;    // PageVisibilityEvent.clear():void
PageVisibilityEvent["isHidden"] = PageVisibilityEvent_isHidden; // PageVisibilityEvent.isHidden():Boolean
```
 
## PageVisibilityEvent.on

PageVisibilityEvent.on(callback:Function):void は page-visibility event の発生でコールバックする関数を登録します。  

callback は、`callback(hiddenState, eventType:String, suspendedTotalTime: Integer)` の形でコールバックします。

- hiddenState
    - ページがバックグラウンドに移行した時に true になり、ページがフォアグラウンドに移行した時には false になります
- eventType
    - "visibilitychange", "webkitvisibilitychange", "pageshow", "pagehide", "focus", "blur" のいずれかになります
- suspendedTotalTime
    - page hidden 中の累計時間です。単位はmsです
    - これまでにページが3秒間hiddenになっていると、この値は3000になります。

```js
PageVisibilityEvent.on(function(hiddenState) {
    console.log(hiddenState ? "page hide" : "page show");
});
```

## PageVisibilityEvent.off

PageVisibilityEvent.off(callback:Function):void は、登録済みの関数を抹消します。  

## PageVisibilityEvent.clear

PageVisibilityEvent.clear():void は、登録済みの関数を全て抹消します。  

## PageVisibilityEvent.isHidden

PageVisibilityEvent.isHidden():Boolean は、page hidden 状態で true を返します。