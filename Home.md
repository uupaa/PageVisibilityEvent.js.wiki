PageVisibilityEvent.js は [page-visibility event](http://www.w3.org/TR/page-visibility/
) が利用できない環境においても、類似したイベント(focus, blur)をハンドリングし、ページの切り替えを包括的にハンドリングする機能を提供する、クロスブラウザライブラリです。

## PageVisibilityEvent.js の使いどころ

PageVisibilityEvent.js の使いどころです。ページの切り替えで何かをしたい場合に利用できます。

- サウンドや BGM を pause / resume する
- ページが隠れた(バックグラウンドになった)タイミングで、通信を控えめにする
- ページが隠れた(バックグラウンドになった)タイミングで、リソースの解放を行う

```js
PageVisibilityEvent.on(function(pageHide) {
    console.log(pageHide ? "page hide" : "page show");

    if (pageHide) {
        sound.pause();
        network.setBackgroundMode();
        resource.gc();
    } else {
        sound.play();
        network.setForegroundMode();
    }
});
```

## ブラウザの対応

各ブラウザで発生するページ切り替えイベントの一覧と [page-visibility event](http://www.w3.org/TR/page-visibility/
) の実装状況(page-visibility spec implement)です。

page-visibility event が利用できない環境でも、PageVisibilityEvent.js が差分を吸収(polyfill)します。

| Browser \ PageEvent | page open | page blur        | page focus       | page close          |
|---------------------|-----------|------------------|------------------|---------------------|
| iOS 5.1 Safari      | pageshow  | pagehide         | pageshow         | (none)              |
| iOS 6.1 Safari      | pageshow  | pagehide         | pageshow         | pagehide            |
| iOS 7.0 Safari      | pageshow  | visibilitychange | visibilitychange | pagehide            |
| Safari 6.0.4        | pageshow  | blur             | focus            | (none)              |
| Safari 6.1.1        | pageshow  | visibilitychange | visibilitychange | pagehide            |
| AOSP Browser 2.3.6  | pageshow  | (none)           | (none)           | pagehide            |
| AOSP Browser 4.0.1  | pageshow  | blur             | focus            | pagehide            |
| AOSP Browser 4.3.x  | pageshow  | blur             | focus            | pagehide            |
| AOSP Browser 4.4.0  | pageshow  | visibilitychange | visibilitychange | pagehide            |
| Chrome Android 32   | pageshow  | visibilitychange | visibilitychange | (none)              |
| Chrome Android 39   | pageshow  | visibilitychange | visibilitychange | pagehide(sometimes) |
| Chrome              | pageshow  | visibilitychange | visibilitychange | pagehide            |

## 注意事項

### Android Browser 2.3.x では blur, focus を知ることができません

Android Browser 2.3.x は、ページ切り替え時に、blur, focus イベントが発生しません。
そのため、他のブラウザと異なり PageVisibilityEvent.js を導入しても、ページの切り替え(blur, focus)を他のブラウザと同じレベルで細かくハンドリングすることができません。
