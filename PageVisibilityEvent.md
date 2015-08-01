## Namespace

PageVisibilityEvent オブジェクトは、WebModule 名前空間以下に配置(`WebModule.PageVisibilityEvent`)されています。  

PageVisibilityEvent.js を読み込む前に [`WebModule.publish = true;`](https://github.com/uupaa/WebModule/wiki/WebModule.js) を行うと、
PageVisibilityEvent オブジェクトを [GLOBAL 名前空間以下に直接配置](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global) できます。




## API


```js
function PageVisibilityEvent() { // @desc PageVisibility event dispatcher.
}

PageVisibilityEvent["on"]       = PageVisibilityEvent_on;       // PageVisibilityEvent.on(callback:Function):void
PageVisibilityEvent["off"]      = PageVisibilityEvent_off;      // PageVisibilityEvent.off(callback:Function):void
PageVisibilityEvent["clear"]    = PageVisibilityEvent_clear;    // PageVisibilityEvent.clear():void
PageVisibilityEvent["isHidden"] = PageVisibilityEvent_isHidden; // PageVisibilityEvent.isHidden():Boolean
PageVisibilityEvent["refHistory"] = PageVisibilityEvent_refHistory; // PageVisibilityEvent.refHistory():Array

```
 
## PageVisibilityEvent.on

PageVisibilityEvent.on(callback:Function):void は page-visibility event の発生でコールバックする関数を登録します。  

callback は、`callback(hiddenState:Boolean, eventType:String, suspendedTime:Integer)` の形でコールバックします。

- hiddenState
    - ページがバックグラウンドに移行した時に true になり、ページがフォアグラウンドに移行した時には false になります
- eventType
    - "visibilitychange", "webkitvisibilitychange", "pageshow", "pagehide", "focus", "blur" のいずれかになります
- suspendedTime
    - ページがバックグラウンド(BG)からフォアグラウンド(FG)に移行した際に、FG - BG の時間が設定されています。単位はmsです
    - ページがフォアグラウンド(FG)からバックグラウンド(BG)に移行したタイミングでは、この値はゼロです。

```js
PageVisibilityEvent.on(function(hiddenState, eventType, suspendedTime) {
    console.log(hiddenState ? "page hide" : "page show", eventType, suspendedTime);
});
```

## PageVisibilityEvent.off

PageVisibilityEvent.off(callback:Function):void は、登録済みの関数を抹消します。  

## PageVisibilityEvent.clear

PageVisibilityEvent.clear():void は、登録済みの関数を全て抹消します。  

## PageVisibilityEvent.refHistory

PageVisibilityEvent.refHistory():Array は、ページの切り替え記録の配列を返します。

配列は、`[ { time:Integer, hidden:Boolean }, ... ]` で構成されます。

- time
    - イベント発生時刻です。単位はmsです。
- hidden
    - ページがフォアグラウンドからバックグラウンドに遷移した場合に true になります

```js
var histories = PageVisibilityEvent.refHistory(); // [ { time, hidden }, ... ] 

histories[0].time;   // event timeStamp 
histories[0].hidden; // true or false
```

## PageVisibilityEvent.isHidden

PageVisibilityEvent.isHidden():Boolean は、バックグラウンド(page hidden)状態で true を返します。