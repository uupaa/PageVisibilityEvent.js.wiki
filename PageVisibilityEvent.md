# PageVisibilityEvent.js

PageVisibilityEvent.js は [page-visibility event](http://www.w3.org/TR/page-visibility/
) が利用できない環境においても、類似したイベント(focus, blur)をハンドリングし、ページの切り替えを包括的にハンドリングする機能を提供する、クロスブラウザライブラリです。

## PageVisibilityEvent.js の使いどころ

PageVisibilityEvent.js の使いどころです。ページの切り替えで何かをしたい場合に利用できます。

- サウンドや BGM を PAUSE / RESUME する
- ページが隠れた(バックグラウンドになった)タイミングで、通信を控えめにする
- ページが隠れた(バックグラウンドになった)タイミングで、リソースの解放を行う

## ブラウザの対応

各ブラウザで発生するページ切り替えイベントの一覧と [page-visibility event](http://www.w3.org/TR/page-visibility/
) の実装状況(page-visibility spec implement)です。

page-visibility event が利用できない環境でも、PageVisibilityEvent.js が差分を吸収(polyfill)します。

| Browser               | page open | page blur         | page focus        | page close | page-visibility spec implement |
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

## Android Browser 2.3.x では blur, focus を知ることができません

Android Browser 2.3.x は、ページ切り替え時に、blur, focus イベントが発生しません。
そのため、他のブラウザと異なり PageVisibilityEvent.js を導入しても、ページの切り替え(blur, focus)を他のブラウザと同じレベルで細かくハンドリングすることができません。
 
<a name="PageVisibilityEvent.on">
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

<a name="PageVisibilityEvent.off">
## PageVisibilityEvent.off

PageVisibilityEvent.off(callback:Function = null):Boolean は、登録済みの関数を抹消します。  
抹消成功で true を返します。抹消失敗や、未登録の場合は false を返します。  
callback に null を指定すると、全ての関数を抹消し、true を返します。

<a name="PageVisibilityEvent.isHidden">
## PageVisibilityEvent.isHidden

PageVisibilityEvent.isHidden():Boolean は、page hidden 状態で true を返します。