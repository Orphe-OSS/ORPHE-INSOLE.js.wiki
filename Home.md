このwikiページでは ORPHE-INSOLE.js を利用してアプリケーションを開発するまでに必要な知識を提供することを目的とします。

## 最初に
以下のコードを実行して ORPHE INSOLEの値を取得してみます。動画に示す通り、vscodeを利用して開発を進めることを前提としています。また、ブラウザ上で正しく動作を確認するためにvscodeの拡張機能である Live Server をインストールをして下さい。
```
<!doctype html>
  <html lang="en">
    <head>
      <meta charset="utf-8">
      <title>ORPHE INSOLE JS</title>
    </head>
    <body>
      <h1>Hello, ORPHE-INSOLE.js!</h1>
      <button onclick="insole.begin();">connect</button>
      <p id="sensor-data"></p>
      <script src="https://cdn.jsdelivr.net/gh/Orphe-OSS/ORPHE-INSOLE.js@latest/dist/orphe-insole.min.js"></script>
      <script>
      var insole = new Orphe(0);
      window.onload = function () {
        // ORPHE INSOLE Init
        insole.setup();
        insole.gotPress = function(press){
          document.getElementById("sensor-data").innerText = JSON.stringify(press)
        }
      }
      </script>
    </body>
  </html>
```
https://github.com/user-attachments/assets/209143e5-e53b-49f0-a1e5-10821334fa3a

### コードの解説
ORPHE-INSOLE.jsでは、[ORPHE-CORE.js](https://github.com/Orphe-OSS/ORPHE-CORE.js) と同じ設計方針でクラスが記述されています。insoleに接続するまでの流れは次の通りです。
1. クラスの初期化（ `var insole = new Orphe(0)` )
2. セットアップ（ `insole.setup()` )
3. コールバック関数の指定 ( `insole.gotPress = function()..` )
4. ユーザ操作によって `insole.begin()` を実行する

必ずプログラムでは上記の手順で初期から接続までを実施するようにして下さい。もしあなたが2つのinsoleを同時に接続する場合は Orphe()のコンストラクタ引数を0,1として分けて下さい。

### コールバック関数
コールバック関数を利用して様々な値を取得することができます。INSOLEから送信されてくるデータはデフォルトではジャイロ、加速度、圧力、クオータニオン情報で、100Hzのサンプリングレートです。デフォルト設定で利用できるコールバック関数は以下の通りです。なお、それぞれの関数引数にはセンサの値の他に、timestamp（センサ値を取得した時間）, serial_number（データ番号）, packet_number（一つのデータの中の何番目か）の値も参照可能です。
```
  gotQuat({w,x,y,z});
  gotEuler({x,y,z});
  gotAcc({x,y,z});
  gotGyro({x,y,z});
  gotConvertedAcc({x,y,z});
  gotConvertedGyro({x,y,z});
  gotPress({values[6]});
```

## 圧力センサー値の取得
ORPHE INSOLEでの特徴的なデータの一つとして、インソール上に配置された圧力センサの値があります。すでに最初のサンプルではその値を取得できていますが、具体的な値へのアクセス方法を紹介します。

`gotPress({values[6]})` となっており、連想配列の中にあるvalues配列に具体的なデータが含まれています。以下のようにコールバック関数を定義を行い、各値にアクセスすることができます。
```
insole.gotPress = function(press){
  for( let v of press.values ){
    console.log(v);
  }
  /* 伝統的な記法の場合
  for( let i = 0; i < 6; i++ ){
    console.log(press.values[i]);
  }
  */
}
```