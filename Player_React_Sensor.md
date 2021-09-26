![Player_React_Sensor_Wiki](https://user-images.githubusercontent.com/86299877/134792030-7db1150d-926c-4029-8ec2-4e42d4ccaeff.png)

# 内容
* 感知範囲の調整は Position や Box Collider の Size を変更してください。
* プレイヤー感知センサーとして独立で使う場合、プレイヤーの接近、離脱を通達する UdonBehaviour を指定してください。
* プレイヤーが範囲内に入った場合、「 Entered Method Name 」の名前の関数を呼び出します。
* プレイヤーが範囲内から出た場合、「 Exited Method Name 」の名前の関数を呼び出します。
* 関数の呼び出しはローカルです。

# Contents
* If you want to change sensor area, change Position or Box Collider's Size.
* If you want to use "Player_React_Sensor" alone, set UdonBehaviour which sensor notifies.
* when player enter sensor area, sensor call " Entered Method Name ".
* when player exit sensor area, sensor call " Exited Method Name ".
* Calling method is locally, it is not synced.