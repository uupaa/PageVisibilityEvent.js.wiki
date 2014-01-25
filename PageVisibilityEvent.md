# PageVisibilityEvent.js

PageVisibilityEvent.js は ブラウザの [visibility change event](http://www.w3.org/TR/page-visibility/
) や、それに類似したイベント(focus, blur)をハンドリングし、ページの切り替えを検出する機能を提供します。

ページの切り替えを検出し、サウンドの再生を PAUSE / RESUME したり、通信を控えめにしたい場合などに、このライブラリが活用できます。

## ブラウザの対応

各ブラウザで発生するページのページ(タブ)切り替えイベントと visibility change event の実装状況です。

visibility change event が利用できない環境でも、PageVisibilityEvent.js がその差分を吸収(polyfill)します。

| Browser               | tab open | tab blur         | tab focus        | tab  close | visibilitychange support |
|-----------------------|----------|------------------|------------------|------------|--------------------------|
| iOS 5.1 MobileSafari  | pageshow | pagehide         | pageshow         | (none)     |  no                      |
| iOS 6.1 MobileSafari  | pageshow | pagehide         | pageshow         | pagehide   |  no                      |
| iOS 7.0 MobileSafari  | pageshow | visibilitychange | visibilitychange | pagehide   |  yes                     |
| Mac Safari 6.0.4      | pageshow | blur             | focus            | (none)     |  no                      |
| Mac Safari 6.1.1      | pageshow | visibilitychange | visibilitychange | pagehide   |  yes                     |
| Android Browser 2.3.6 | pageshow | (none)           | (none)           | pagehide   |  no                      |
| Android Browser 4.0.1 | pageshow | blur             | focus            | pagehide   |  no                      |
| Chrome for Android 32 | pageshow | visibilitychange | visibilitychange | (none)     |  yes                     |
| Mac Chrome 33         | pageshow | visibilitychange | visibilitychange | pagehide   |  yes                     |

Android 2.3.x は、タブ切り替え時に、blur, focus イベントが発生しないため、他のブラウザと異なり PageVisibilityEvent.js を導入してもページの切り替えをハンドリングできません。
 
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