## API

```js
function PageVisibilityEvent() { // @desc PageVisibility event dispatcher.
}

PageVisibilityEvent["on"]       = PageVisibilityEvent_on;       // PageVisibilityEvent.on(callback:Function):Boolean
PageVisibilityEvent["off"]      = PageVisibilityEvent_off;      // PageVisibilityEvent.off(callback:Function):Boolean
PageVisibilityEvent["clear"]    = PageVisibilityEvent_clear;    // PageVisibilityEvent.clear():void
PageVisibilityEvent["isHidden"] = PageVisibilityEvent_isHidden; // PageVisibilityEvent.isHidden():Boolean
```
 
## PageVisibilityEvent.on

PageVisibilityEvent.on(callback:Function):void は page-visibility event の発生でコールバックする関数を登録します。  

callback は、`callback(pageHide:Boolean, eventType:String)` の形でコールバックします。  
pageHide は、ページがバックグラウンドに移行した時に true になり、ページがフォアグラウンドに移行した時には false になります。  
eventType は、"visibilitychange", "webkitvisibilitychange", "pageshow", "pagehide", "focus", "blur" のいずれかになります。

```js
PageVisibilityEvent.on(function(pageHide) {
    console.log(pageHide ? "page hide" : "page show");
});
```

## PageVisibilityEvent.off

PageVisibilityEvent.off(callback:Function = null):void は、登録済みの関数を抹消します。  

## PageVisibilityEvent.clear

PageVisibilityEvent.clear():void は、登録済みの関数を全て抹消します。  

## PageVisibilityEvent.isHidden

PageVisibilityEvent.isHidden():Boolean は、page hidden 状態で true を返します。