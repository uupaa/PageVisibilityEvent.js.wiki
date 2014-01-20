# PageVisibilityEvent.js

PageVisibilityEvent.js は ブラウザの [visibility change event](http://www.w3.org/TR/page-visibility/
) や、それに類似したイベント(focus, blur)をハンドリングし、ページの切り替えを検出する機能を提供します。

ページの切り替えを検出し、サウンドの再生を PAUSE / RESUME したり、通信を控えめにしたい場合などに、このライブラリが活用できます。

## ブラウザ毎の PageVisibilityEvent の実装状況

ブラウザ毎の PageVisibilityEvent の実装状況です。

visibility change event が利用できない環境は、このライブラリがその違いを吸収します( compatibility:polyfilled )。 
    
Android 2.3.x は、タブ切り替え時に、blur, focus イベントが発生しないため、正しく動作しません。

| Browser               | tab open | tab blur         | tab focus        | tab  close | compatibility  |
|-----------------------|----------|------------------|------------------|------------|----------------|
| iOS 5.1 MobileSafari  | pageshow | pagehide         | pageshow         | (none)     |  polyfilled    |
| iOS 6.1 MobileSafari  | pageshow | pagehide         | pageshow         | pagehide   |  polyfilled    |
| iOS 7.0 MobileSafari  | pageshow | visibilitychange | visibilitychange | pagehide   |    ready       |
| Mac Safari 6.0.4      | pageshow | blur             | focus            | (none)     |  polyfilled    |
| Mac Safari 6.1.1      | pageshow | visibilitychange | visibilitychange | pagehide   |    ready       |
| Mac Chrome 33         | pageshow | visibilitychange | visibilitychange | pagehide   |    ready       |
| Chrome for Android 32 | pageshow | visibilitychange | visibilitychange | (none)     |    ready       |
| Android Browser 2.3.6 | pageshow | (none)           | (none)           | pagehide   | none(not work) |
| Android Browser 4.0.1 | pageshow | blur             | focus            | pagehide   |  polyfilled    |
 
<a name="PageVisibilityEvent.on">
## PageVisibilityEvent.on

PageVisibilityEvent.on(callback:Function):Boolean は、Page visibility event の発生で、コールバックする関数を登録します。  
関数は複数登録できますが、同じ関数は一度しか登録できません。
登録成功で true を返します。

callback は、`callback(pageHide:Boolean, eventType:String)` の形でコールバックします。

```js
PageVisibilityEvent.on(function(pageHide) {
    console.log(pageHide ? "page hide" : "page show");
});
```

<a name="PageVisibilityEvent.off">
## PageVisibilityEvent.off

PageVisibilityEvent.off(callback:Function = null):Boolean は、登録済みの関数を抹消します。  
抹消成功で true を返します。

callback に null を指定すると、全ての関数を抹消し、true を返します。

<a name="PageVisibilityEvent.isHidden">
## PageVisibilityEvent.isHidden

PageVisibilityEvent.isHidden():Boolean は、page が hidden 状態で true を返します。