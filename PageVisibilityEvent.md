## Namespace

Entity of PageVisibilityEvent module is located in the global.WebModule.PageVisibilityEvent.  
If you want [publish to global namespace](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global).

> PageVisibilityEvent モジュールの実体は、global.WebModule.PageVisibilityEvent にあります。  
> [global 名前空間に直接公開](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global)する事もできます。その場合は global.PageVisibilityEvent でもアクセス可能になります。

## API

- [PageVisibilityEvent.enable](#pagevisibilityeventenable)
    - PageVisibilityEvent が利用可能な場合に true を返します
- [PageVisibilityEvent.on](#pagevisibilityeventon)
    - page visibility イベントをハンドリングする関数を登録します
- [PageVisibilityEvent.off](#pagevisibilityeventoff)
    - page visibility イベントをハンドリングする関数の登録を解除します
- [PageVisibilityEvent.end](#pagevisibilityeventend)
    - page visibility イベントをハンドリングする関数の登録を全て解除し、イベントハンドリングを終了します
- [PageVisibilityEvent.isHidden](#pagevisibilityeventishidden)
    - 現在の page visibility が hidden なら true を返します。

## PageVisibilityEvent.on

PageVisibilityEvent.on(**callback**:Function):void は page visibility event の発生でコールバックする関数を登録します。  

**callback** は、**callback**(**hidden**:Boolean, **eventType**:String):void の形でコールバックします。

**callback** は二重登録できません。既に登録されている場合は無視します。

- hidden
    - ページがバックグラウンドに移行した時に true になり、ページがフォアグラウンドに移行した時には false になります
- eventType
    - "visibilitychange", "webkitvisibilitychange", "pageshow", "pagehide", "focus", "blur" のいずれかになります

```js
if (PageVisibilityEvent.enable) {
    PageVisibilityEvent.on(function(hidden, eventType) {
        console.log(hidden ? "page hide" : "page show", eventType);
    });
}
```

## PageVisibilityEvent.off

PageVisibilityEvent.off(**callback**:Function):void は、登録済みの関数を抹消します。  

## PageVisibilityEvent.end

PageVisibilityEvent.end():void は、リソースを解放します。

- 登録済みの関数を全て抹消します
- PageVisibilityEvent.end() 実行後は PageVisibilityEvent.on() は機能しません

```js
PageVisibilityEvent.end();
```

## PageVisibilityEvent.isHidden

PageVisibilityEvent.isHidden():Boolean は、バックグラウンド(page hidden)状態で true を返します。

```js
if (PageVisibilityEvent.enable) {
    console.log( PageVisibilityEvent.isHidden() ); // true or false
}
```

