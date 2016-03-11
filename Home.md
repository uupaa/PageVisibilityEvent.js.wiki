PageVisibilityEvent.js は [page-visibility event](http://www.w3.org/TR/page-visibility/) 機能をシミュレートする軽量なクロスブラウザライブラリです。

## Features

- [page-visibility event](http://www.w3.org/TR/page-visibility/) が利用できない環境においても、類似したイベント(pagehide, pageshow, focus, blur)をハンドリングし、タブ(HTMLページ)の切り替えを包括的にハンドリングする機能を提供します
- WebKit/Blink系ブラウザで利用できます
    - AOSP(Android) Browser 2.x では動作しません
- タブを切り替えるタイミング(バックグラウンド ⇔ フォアグラウンド)で、任意のアクションを起こすことができます
    - page hidden のタイミングでサウンドやBGMを一時停止し、 page showで再開することができます
    - page hidden のタイミングで通信を控えめにしたり、リソースの解放を行う事ができます

```js
function pageBuild() {
    PageVisibilityEvent.on(handlePageVisibilityEvent);
}
function pageRelese() {
    PageVisibilityEvent.off(handlePageVisibilityEvent);
}
function isPageBackgroundMode() {
    return PageVisibilityEvent.isHidden();
}

function handlePageVisibilityEvent(hiddenState,          // @arg Boolean - true is hidden.
                                   eventType,            // @arg EventTypeString - "visibilitychange" or "webkitvisibilitychange" or  "pageshow" or  "pagehide" or "focus" or "blur"
                                   suspendedTotalTime) { // @arg Integer - suspended total time (unit: ms)
    console.log(hiddenState ? "page hide" : "page show");

    if (hiddenState) {
        sound.pause();
        network.setBackgroundMode();
        pageResource.gc();
    } else {
        sound.play();
        network.setForegroundMode();
    }
});
```

## List of events that occur in the page switching

https://github.com/uupaa/PageVisibilityEvent.js/blob/master/test/trace.html から収集した、
ブラウザ毎のページを表示/非表示タイミングで発生するイベントの一覧です。

| Browser             | page open | page blur        | page focus       | page close |
|---------------------|-----------|------------------|------------------|------------|
| iOS 5.1 Safari      | pageshow  | pagehide         | pageshow         | (none)     |
| iOS 6.1 Safari      | pageshow  | pagehide         | pageshow         | pagehide   |
| iOS 7.0 Safari      | pageshow  | visibilitychange | visibilitychange | pagehide   |
| Safari 6.0.4        | pageshow  | blur             | focus            | (none)     |
| Safari 6.1.1        | pageshow  | visibilitychange | visibilitychange | pagehide   |
| AOSP Browser 2.3.6  | pageshow  | (none)           | (none)           | pagehide   |
| AOSP Browser 4.0.1  | pageshow  | blur             | focus            | pagehide   |
| AOSP Browser 4.3.x  | pageshow  | blur             | focus            | pagehide   |
| AOSP Browser 4.4.0  | pageshow  | visibilitychange | visibilitychange | pagehide   |
| Chrome for Android 32   | pageshow  | visibilitychange | visibilitychange | (none)     |
| Chrome for Android 39   | pageshow  | visibilitychange | visibilitychange | pagehide   |
| Chrome              | pageshow  | visibilitychange | visibilitychange | pagehide   |

### AOSP Browser 2.x をサポートできない理由

AOSP(Android) Browser 2.x 系では、
ページの切り替えでイベント(blur, focus)が発生しないため、
他のブラウザと同じように polyfill で機能を代替する事ができず、  
PageVisibilityEvent.js を導入してもハンドリングすることはできません。
