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

PageVisibilityEvent.on(callback:Function):Boolean は、page-visibility event の発生で、コールバックする関数を登録します。  
関数は複数登録できますが、同じ関数は一度しか登録できません。
登録成功で true を返します。登録失敗や、既に済みの場合は false を返します。

callback は、`callback(pageHide:Boolean, eventType:String)` の形でコールバックします。  
pageHide は、ページがバックグラウンドに移行した時に true になります。ページがフォアグラウンドに移行した時には false になります。  
eventType は、"visibilitychange", "webkitvisibilitychange", "pageshow", "pagehide", "focus", "blur" のいずれかになります。通常利用では eventType を利用する機会はないでしょう。

```js
PageVisibilityEvent.on(function(pageHide) {
    console.log(pageHide ? "page hide" : "page show");
});
```

## PageVisibilityEvent.off

PageVisibilityEvent.off(callback:Function = null):Boolean は、登録済みの関数を抹消します。  
抹消成功で true を返します。抹消失敗や、未登録の場合は false を返します。  
callback に null を指定すると、全ての関数を抹消し、true を返します。

## PageVisibilityEvent.isHidden

PageVisibilityEvent.isHidden():Boolean は、page hidden 状態で true を返します。