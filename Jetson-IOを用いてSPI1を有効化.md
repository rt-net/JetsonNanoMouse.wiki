Jetson-IOを用いてSPI1を有効化する方法を紹介します。

この方法はL4T R32.3.1以降で有効です。

* R32.3.1
* R32.4.2
* R32.4.3

で確認しています。

L4Tのバージョンについては以下のコマンドで確認することができます。

```sh
$ head -n1 /etc/nv_tegra_release | sed -E "s/# (R[0-9]*) .*REVISION: ([0-9\.]*),.*/\1.\2/g"
```

例）
```sh
$ head -n1 /etc/nv_tegra_release | sed -E "s/# (R[0-9]*) .*REVISION: ([0-9\.]*),.*/\1.\2/g"
R32.4.3
```


## Jetson-IOの起動

端末を開き、Jetson-IOを以下のコマンドで起動します。

```
$ sudo /opt/nvidia/jetson-io/jetson-io.py
```

![Image from Gyazo](https://i.gyazo.com/e9ddb09a8c447405a5c8bfe19d9937ac.png)

## `spi1`を有効にするfunctionとして選択

`Configure 40-pin expansion header`を選択し、`spi1`を有効にするfunctionとして選択します。
`spi1`の選択状態を切り替えるには`spi1`の行までカーソルを移動してスペースキーでトグルします。
`[*]`となっていれば選択、`[ ]`となっていれば未選択です。

![Image from Gyazo](https://i.gyazo.com/7df57a8cc6e53d1f9638fb1e3821c3a3.png)
![Image from Gyazo](https://i.gyazo.com/5fc099a0f3ed8e0e4cabeded2b2dee68.png)

## 設定の反映

function選択後は`Back`を選び、メニューに戻ります。

`Select one of the following options:`と言われるので、`Save and reboot to reconfigure pins`を選択して再起動します。

![Image from Gyazo](https://i.gyazo.com/4ec3b8e1f6d982967519db5814e404c4.png)
![Image from Gyazo](https://i.gyazo.com/638ae843e13e30b10ad710adb01b6801.png)
![Image from Gyazo](https://i.gyazo.com/a464d4e059571a0aacc08e778bdc9417.png)
