![Hierarchy_Wiki](https://user-images.githubusercontent.com/86299877/134791300-7f54ca25-5b8f-4afb-8190-ff8b5f0d09f6.png)

# 仕組み

* 「Player_React_Sensor」がプレイヤーの接近・離脱を感知し、「Auto_Mover」に通知します。
* 「Auto_Mover」で同期変数の更新、ドアの開閉アニメーションを制御しています。
* デフォルトで用意しているアニメーションでは、「Auto_Mover」の子である「Door_Left」「Door_Right」を移動させています。

# How it works

* When "Player_React_Sensor" detects Player's move, it call method of "Auto_Mover".
* "Auto_Mover" manages synced variables and animator having door move animation.
* In the default animation, it moves "Door_Left" and "Door_Right" which is children objects of "Auto_Mover"