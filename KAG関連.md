KAG関連のことを書いていきます

## KAGからTJSに制御を移すには
武王、太公に問うて曰く、「KAGで対応しきれない処理を行うためにTJSを直接用いたい如何にすればよいだろう」  
太公曰く、「"[waittrig]タグを使うことでKAGの制御をいったん止め、TJSスクリプトを実行することができます。"」  
  
武王、続けて曰く「ではTJSからKAGへ制御を戻すにはどうすればよいのか」  
太公、答へて曰く「TJSからkag.trigger()メソッドもしくはkag.conductor.trigger()メソッドでトリガーを引けば戻ることができます」  
  
とりあえずサンプル
  
**kagtrig.tjs**　　
```
var lay = new Layer(kag, kag.primaryLayer);
lay.width=kag.innerWidth;
lay.height=kag.innerHeight;
lay.fillRect(50,50,999,999, 0xFFFF0000);
lay.visible=true;

lay.onClick = function(x, y)
{
    kag.trigger("tjstrig");
};
```

**first.ks**　　
```
[wait time=200]
*start|スタート
[cm]
こんにちは。
[iscript]
Scripts.execStorage("scenario/kagtrig.tjs");
[endscript]
[waittrig name="tjstrig"]
```
  
これでKAGの制御を止めてTJSで制御ができるようになる.(試しに赤部分をクリックする前後でメッセージ部分を右クリックして動作を比較してみるとよい)　　
赤く塗りつぶされた部分をクリックするとkag.trigger("tjstrig")が実行され,[waittrig]タグで停止した部分からKAGのスクリプトが再開される.  
~~※kag.current.parentはウインドウのプライマリレイヤだとおもわれる。~~   
よくよく考えたら```kag.primaryLayer```のほうがよかった
 
赤く塗りつぶししたレイヤも消したい場合以下のようにすればよい  
```
lay.onClick = function(x, y){　　
    kag.trigger("tjstrig");　　
    invalidate lay;　　
};
```
　　
太公、続けて曰く「しかし、これでは複数の問題が発生しますが、これはまた後日追記します.」
  
http://hpcgi1.nifty.com/gutchie/wifky/wifky.pl?p=Inside+KAG3+-+%A5%B7%A5%B9%A5%C6%A5%E0%B4%D8%CF%A2
