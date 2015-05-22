KAG関連のことを書いていきます

## KAGのGUIの構成は?
武王、太公に問うて曰く、「KAGの画面構成について聞きたい. まず初めにKAGを使用した時のウインドウの仕組みはどうなっているのか.」    
太公曰く、「吉里吉里でGUIを扱うクラスといえば吉里吉里組み込みの_Window_クラスと_Layer_クラスなどであったが, KAGではそれらのサブクラスである_KAGWindow_クラスと_KAGLayer_クラスが用意されています.また, 親ウインドウとなるKAGWindowオブジェクトはグローバル変数_kag_で最初から定義されています.」  
続けて曰く、「今回は画面だけに焦点を絞って説明しますが画面は以下のような構成になっています」  

***

* ウインドウ  
	* プライマリレイヤ  
		* 前景レイヤ  
		* 背景レイヤ  
		* メッセージレイヤとか  
	* メニューバーとか  

***

太公曰く、「ですから, このプライマリレイヤの子レイヤーを新しく作成し, 前面に表示させれば問答無用で画面の制空権を奪えます.」  
**Sample**　　
```
var lay = new Layer(kag, kag.primaryLayer);
lay.width=kag.innerWidth;
lay.height=kag.innerHeight;
lay.fillRect(0,0,999,999, 0xFFFF0000);
lay.visible=true;
```
  
***

## KAGからTJSに制御を移すには(KAGの動作を一時停止させるには)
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
