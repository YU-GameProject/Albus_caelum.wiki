吉里吉里とTJSのあれこれ
## Layerクラスは相対座標しか扱えない
Layerクラスで扱う座標はすべて親レイヤや自レイヤの相対座標を使用しているため, ウインドウ上での絶対座標が必要な時は自レイヤーからプライマリレイヤまでのすべての祖先レイヤーの左上端部の相対座標が必要になります.  
※注意, サブクラスで絶対座標を求める実装をする場合, 再帰関数でプライマリレイヤーを辿ることはおそらく不可能です(途中でLayerクラス等があるとそのクラスには再帰関数が存在しないため)
  
以下Layerクラスの座標が関係しそうなメンバ一覧のメモ
* Layer.affineBlend()  
* Layer.affineCopy()  
* Layer.affinePile()  
* Layer.blendRect()  
* Layer.colorRect()  
* Layer.copyRect()  
* Layer.drawText()  
* Layer.fillRect()  
* Layer.getLayerAt()  
* Layer.getMainPixel()  
* Layer.getMaskPixel()  
* Layer.getProvincePixel()  
* Layer.operateAffine()  
* Layer.operateRect()  
* Layer.operateStretch()  
* Layer.pileRect()  
* Layer.piledCopy()  
* Layer.setAttentionPos()  
* Layer.setClip()  
* Layer.setCursorPos()  
* Layer.setImagePos()  
* Layer.setImageSize()  
* Layer.setMainPixel()  
* Layer.setMaskPixel()  
* Layer.setPos()  
* Layer.setProvincePixel()  
* Layer.stretchBlend()  
* Layer.stretchCopy()  
* Layer.stretchPile()  
  
* Layer.attentionLeft  
* Layer.attentionTop  
* Layer.clipLeft  
* Layer.clipTop  
* Layer.cursorX  
* Layer.cursorY  
* Layer.imageLeft  
* Layer.imageTop  
* Layer.left  
* Layer.top  

## Layerクラスでレイヤーをの描画をクリアするには
画面をまっさらにしたい場合colorRect()メソッドを用いればいい. opa=-255と指定すれば指定範囲が透明になる。
lay.colorRect(0, 0, 9999, 9999, 0x000000, -255);

## 雑多なこと
* JTSが影響を受けた言語のJavaScriptの雛形のECMAScriptでもwithという構文があるが、現在ではもはや非推薦になっている

## 吉里吉里ZのTimerクラスのはなし
intervalプロパティが0の場合タイマーイベントが実行されない模様。
かといって0.0001みたいな小さなしても関数呼び出しなどで遅延が生じるためイベントキューにたまってるイベントを即時実行(待ち時間0, interval=0)したい場合intervalセット時に直接イベントハンドラを実行した方がよいかもしれない。