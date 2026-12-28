
[torabo-tsuki LP](https://github.com/sekigon-gonnoc/torabo-tsuki-lp)用のZMKファームウェア

* _centralがついているuf2をトラックボールがついている方に、_peripheralを反対側に書き込んでください
* 左右どちらにもトラックボールをつけない場合は、次のどちらかの組み合わせで書き込んでください。PCと接続するのは_central側です
  * 左手をcentralにする: 左手に`torabo_tsuki_lp_no_ball_left_central`、右手に`torabo_tsuki_lp_right_peripheral`
  * 右手をcentralにする: 右手に`torabo_tsuki_lp_no_ball_right_central`、左手に`torabo_tsuki_lp_left_peripheral`
* キーマップはkeymap-editorおよびzmk-studioで編集できます