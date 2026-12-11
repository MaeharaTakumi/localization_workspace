# 開発ログ

自己位置推定（`localizer_rl` コンテナ、`localization_bringup` の `robot_localization` ブランチ）の開発の記録。
新しい作業は末尾に追記する。各項目は「目的・やったこと・結果（数値）・図」。図は `results/`、
プログラムは `localization_tools/`（自己位置推定コンテナ `localizer_rl` の `/root/localization_tools` で実行）。
Gazebo の検証は「左 1 周 → 右 1 周 → 3 秒前進」（1 rad/s・1.5 m/s）。誤差は `/ekf_pose`（LiDAR）と真値の差。
Gazebo コンテナに加えた変更は `gazebo_changes.md`。

---

## 2026-10-11

### 1. robot_localization の追加（既存の ekf_localizer はそのまま）

- 目的：自作 EKF（`ekf_localizer`）を残したまま robot_localization を試す。
- やったこと：
  - 新しいコンテナ `localizer_rl`（`../localizer_rl_docker`、`localizer_ekf_docker` が基準）
  - launch 引数 `estimator`（既定 `ekf_localizer`）。robot_localization は 2 段 EKF（odom 側・map 側）
  - `robot_localization_adapter.py`：NDT の LiDAR の姿勢を base に変換し共分散を付ける、`/initialpose` で 2 つの EKF をリセット、
    `/ekf_pose`（map→LiDAR）を出す
- 結果：合成データのテストと Gazebo の実走行（26 m）で動作を確認。xy 誤差は ekf_localizer 4.4 cm、robot_localization 4.5〜4.7 cm。
  取付の TF は Gazebo の URDF から取る（launch からも出すと親が 2 つになり、z 0.16 m・yaw 1° のずれが出た）。

### 2. 回転の検証

- 結果：回転中の yaw 誤差は ekf_localizer 0.79°、robot_localization 1.41°。回転の切り替えで両方とも約 10° 跳ねる。
  時間で指令すると実際の回転は約 328° だったので、真値の yaw で 360° 回り切るまで回すようにした（`drive_spin.py`）。

![](dev_log_images/spin_results.png)

### 3. robot_localization の調整

- 原因：robot_localization は指定時刻の TF が無いと黙って最新の TF を使う（`lookupTransformSafe`）。回転中に yaw がずれる。
- やったこと：odom 側 200 Hz、map 側 `transform_timeout` 0.05 s、`vyaw` のプロセスノイズ 1.0。
- 結果：回転中の yaw 誤差 1.90 → 1.09°（ekf_localizer 1.05°）、angle_diff 平均 1.44 → 1.03°、切り替え時の angle_diff 10.0 → 4.3°。

![](dev_log_images/spin360_results.png)

### 4. NDT 単体との比較・処理時間

- 結果：NDT 単体は yaw の誤差が小さく切り替えでも跳ねないが、点群から平均 50 ms（最大 165 ms）遅れて 10 Hz で届き、
  止まっていても y が ±3 cm ばたつく。NDT の位置合わせは動いている間 35〜41 ms。

![](dev_log_images/spin360_ndt_compare.png)

![](dev_log_images/axes_timing.png)

### 5. オドメトリの R を時変に（速さ・加速度に応じて）

- 結果：ばらつき（±0.04）を超える改善なし。ω に応じて R を大きくすると ekf_localizer は悪化。ROS 2 の標準に同じ機能はない。

### 6. オドメトリの遅れの補正（`odom_delay` 0.09 s）と Q

- 結果：速度が変わる 4 つの瞬間の yaw 誤差の最大の平均が ekf_localizer 4.3 → 3.3°、robot_localization 3.6 → 2.5〜3.1°
  （NDT 単体 1.7°）。→ 2026-10-12 にやめた（9.）。

![](dev_log_images/transition_compare.png)

![](dev_log_images/velocity_zoom.png)

### 7. 車輪からオドメトリへの変換と omega の倍率

- 結果：diff_drive_controller の式と値は正しい。車輪が滑り、実効的な車輪間隔が 0.532〜0.535 m（設定 0.492 m）なので
  omega が約 8.5 % 大きい。Gazebo の `wheel_separation_multiplier` 1.085 で一致を確認して戻し、推定側の `odom_scale` 0.922 で補正。
  定常の回転中の yaw 誤差 ekf_localizer 0.57 → 0.18°、robot_localization 0.83 → 0.50°。

![](dev_log_images/scale_summary.png)

### 8. 通信をローカルに限定

- Gazebo の `.bashrc` で Gazebo 自体の通信を 127.0.0.1 に（`gazebo_changes.md`）。ROS 2 は以前から localhost のみ。

---

## 2026-10-12

### 9. 遅れの補正をやめ、車輪の角速度からオドメトリ

- 理由（ユーザーの指摘）：0.09 s 戻したオドメトリは動き出しが真値より早すぎる。
- 原因：diff_drive_controller のオドメトリは 0.2 s の移動平均で、段差が 0.2 s の直線になる（真値 60〜70 ms、オドメトリ 160 ms）。
- やったこと：`joint_state_odometry.py`（`/wheelchair/joint_states` の車輪の角速度から v・omega。未 commit）。
- 結果：反転の yaw の跳ね ekf_localizer 5.2 → 1.25°。回転→前進は悪化。

![](dev_log_images/omega_slope.png)

### 10. Gazebo の移動平均を 1 に（ユーザー許可）

- やったこと：Gazebo の `controller.yaml` に `velocity_rolling_window_size: 1`（0.2 s → 0.02 s。`gazebo_changes.md`）。
- 結果：omega の遅れ +98 → +2〜3 ms、立ち上がり 160 → 40 ms（真値 60〜70 ms）、ばらつき 0.010 → 0.014 rad/s（真値 0.014）。
  倍率は変わらない（0.923）。v は車輪の滑りで真値より約 60 ms 早く変わる（移動平均で隠れていた）。

![](dev_log_images/odom_window_omega.png)

![](dev_log_images/odom_window_v.png)

![](dev_log_images/odom_scale_omega.png)

### 11. ekf_localizer：移動平均 10 → 1 の比較

- 方法：同じ録画（`spin360_w1_ekf`）を再生し、オドメトリだけを変える。変更前（移動平均 10）は同じ走行の車輪の回転角から
  作り直した入力（`localization_tools/eval/make_window_bag.py`。作り方は実物と RMS 0 で一致）。パラメータは同じ（`odom_scale` 0.922、`odom_delay` 0、Q・R）。
  各 2 回（NDT 単体は 1 回）。
- 結果（yaw 誤差 [deg]、2 回の平均）：

  | | 回転開始 | 反転 | 回転→前進 | 停止 | 定常の回転中 | angle_diff 平均 |
  |---|---|---|---|---|---|---|
  | 移動平均 10（変更前） | 5.02 | 10.20 | 1.54 | 4.10 | 0.17 | 0.25 |
  | 車輪の角速度（joint_states） | 1.34 | 1.32 | 3.14 | 5.77 | 0.21 | 0.23 |
  | **移動平均 1（変更後）** | **0.69** | **1.69** | 3.95 | 4.91 | 0.18 | 0.18 |
  | NDT 単体（参考） | 1.70 | 1.78 | 1.95 | 1.20 | 0.71 | 3.91 |

- 回転開始・反転の跳ねは NDT 単体より小さくなった（推定の omega が真値と同じ時刻に変わる）。
- 回転→前進・停止は悪化：オドメトリの omega が車体と違う動きをするため。回転→前進では車輪が先に回転をやめ
  （|omega| が半分になるのが真値より 90 ms 早い）、停止では車体がブレーキで向きを変える（0.5 s で真値 −4.35°）のに
  オドメトリは逆向き（+1.43°）。移動平均 10 はこれをならして偶然ごまかしていた。Q・R はまだ調整していない。

![](dev_log_images/ekf_w1_transitions.png)

![](dev_log_images/ekf_w1_summary.png)

![](dev_log_images/ekf_w1_timeseries.png)


### 12. プログラムの整理・実運用のオドメトリ

- `tools/` を `localization_tools/`（git で管理）にまとめ、用途ごとに `noise/`（R を決める）・`eval/`（再生・評価・調整）・
  `plot/`（図）・`gazebo/`（走行）・`test/` に分けた。実行は `localizer_rl` の `/root/localization_tools`（`sync.sh` で写す）。
- 実運用の Gazebo のオドメトリは `/wheelchair/odom`（移動平均 1）に戻した（`gazebo.yaml`）。`joint_state_odometry` は
  環境ファイルに書いたときだけ起動する任意の機能として残す。

### 13. 観測ノイズ R を真値なしで求める

- 目的：R を実際の観測値の共分散から、実機と同じく真値なしで決める。
- 方法（`localization_tools/noise/estimate_noise.py`）：指令が一定の区間（変化の 0.5 s 後から次の変化の 0.1 s 前まで）で、
  各観測から前後 0.5 s の局所 1 次式（滑らかな真の動き）を除いた残差の分散を R とする（当てはめの自由度は補正）。
  NDT は取付で車体の姿勢に直してから当てはめ、LiDAR の姿勢に戻した値との差（map 座標）。動いている区間（旋回・直進）の値を使う。
- 結果（調整用の録画 `spin360_w1_ekf`。標準偏差）：

  | | オドメトリ v | オドメトリ omega | NDT x | NDT y | NDT z | NDT roll | NDT pitch | NDT yaw |
  |---|---|---|---|---|---|---|---|---|
  | 真値なし（R に使う） | 0.0016 m/s | 0.0098 rad/s | 4.0 mm | 8.2 mm | 4.9 mm | 0.039° | 0.039° | 0.23° |
  | 真値との差（検算） | 0.0029 | 0.019 | 3.8 | 7.6 | 5.2 | 0.12 | 0.12 | 0.20 |
  | 確認用の録画（真値なし） | 0.0018 | 0.0100 | 3.5 | 6.2 | 3.1 | 0.042 | 0.034 | 0.23 |

  今までの R（σ）：オドメトリ v 0.05 m/s・omega 0.07 rad/s、NDT x・y・z 100 mm、roll・pitch 9.9°、yaw 1.8°。
- NDT の x, y, z, yaw は真値との差とよく合う。roll・pitch は真値なしの方が小さい（向きによってゆっくり変わる誤差は
  局所 1 次式に吸収されるため）。オドメトリの真値との差には、真値（姿勢の微分）自体のばらつきも入る。
  2 本の録画でほぼ同じ値になった。
- 時間的なつながりの補正（R_eff = 分散 x 積分相関時間 tau_int。tau_int も残差の自己相関から真値なしで求める）：
  tau_int はオドメトリ omega 11、NDT roll・pitch 6〜7、x・y・yaw 1.4、v・z 1。roll・pitch の標準偏差は 0.10°
  （真値との差 0.12° に近づく）、オドメトリ omega は 0.033 rad/s。2 本の録画で同じ値。

![](dev_log_images/noise_spin360_w1_ekf_segments.png)

![](dev_log_images/noise_spin360_w1_ekf_summary.png)

### 14. Q の調整（ekf_localizer）

- 方法：調整用の録画（`spin360_w1_ekf`）を再生して Q の候補を比べ、良いものを繰り返し、調整に使っていない録画
  （`spin360_w1_ekf2`）で確かめる。スコアは今の設定との比（速度が変わる瞬間の跳ね・定常の回転中の yaw 誤差・
  angle_diff・xy 誤差の平均。小さいほど良い。同じ設定でも ±0.05 程度ばらつく）。結果は `eval/results/results_qr*.jsonl`、
  まとめは `eval/aggregate.py`。
- 結果：
  - 新しい R で Q を今のまま：スコア 3.3（大きく悪化）。R が 60〜600 倍小さくなり、NDT を強く信じすぎる。
  - Q を下げると今の設定と同じくらいになる。安定していたのは x・y 5e-3、z 5e-4、roll・pitch 5e-3、yaw 5e-4
    （v 0.05・omega 10 は今のまま）で、調整用の録画で 0.98〜1.08（今の設定 0.98〜1.02）。
  - 調整に使っていない録画では、今の設定 1.00（0.94〜1.11）に対して 1.47（1.35〜1.71）。定常の回転中の yaw 誤差
    0.19 → 0.30°、angle_diff 0.20 → 0.45°。速度が変わる瞬間の跳ねは同じ。
  - 時間的なつながりを補正した R_eff でも、同じ設定で 1.03 と 2.95 のように流すたびに大きく変わる。
- 原因：R が小さいと、EKF が遅れて届く NDT の解に飛びつき、それが次の NDT の初期値になるので、NDT と EKF の間で
  振動が起きることがある（下の図。同じ設定の 2 回の再生で、2 回目は左回転中に yaw が ±2° で振動し angle_diff が約 2.5°）。
  今の大きな R ではオドメトリの予測を主に使うので、この循環が弱い。測った R（NDT のばらつき）は、
  循環がうまく働いているときの値。
- 結論：`gazebo.yaml` の R・Q は今のまま（変えていない）。

![](dev_log_images/qr_ekf_summary.png)

![](dev_log_images/qr_unstable.png)

### 15. NDT の R を「真値 + ノイズ」の初期値で求める

- 目的：EKF との循環（EKF の推定が NDT の初期値になる）から切り離して、NDT そのものの誤差を測る（ユーザー指示）。
- 方法（`localization_tools/noise/ndt_init_noise.py`）：
  - `gazebo/drive_stops.py` で 13 か所に 5 s ずつ止まる走行を録る（`stops_ekf`。初期位置で 45° ずつ 8 方向、1.5 m 先で 90° ずつ 5 回）。
  - 真値は止まった区間（始めの 1 s を除く）の `/wheelchair/pose` の平均。
  - NDT だけを起動して点群を流し直す。初期値は「真値 + 正規分布のノイズ」。ノイズの標準偏差は運用中の EKF の誤差
    （動いている間の rms：xy 4〜6 mm、z 2〜6 mm、yaw 0.5°。最大 50 mm・27 mm・4.9°）の 2〜4 倍で、
    x・y 20 mm、z 10 mm、roll・pitch 0.3°、yaw 1°。
  - ノイズなし 1 回、ノイズあり 3 回（各 530 スキャン）。止まった区間ごとの平均を引いた誤差の分散を R_ndt とする。
- 結果（NDT の誤差の標準偏差）：

  | | x | y | z | roll | pitch | yaw |
  |---|---|---|---|---|---|---|
  | 初期値 = 真値 | 0.3 mm | 0.3 mm | 0.3 mm | 0.003° | 0.003° | 0.03° |
  | 初期値 = 真値 + ノイズ（R_ndt） | 14 mm | 28 mm | 21 mm | 0.20° | 0.18° | 0.74° |
  | 今の R | 100 mm | 100 mm | 100 mm | 9.9° | 9.9° | 1.8° |

  - 初期値が真値なら NDT の解はほとんどばらつかない。ずれた初期値からは、真値の近くの別の解（局所解）に収束する。
    yaw は +1° と −1.2°、y は ±40 mm に解が集まる（初期値の yaw が 0.5° 以上ずれると、ずれと逆の側の解になることが多い）。
    R が小さいときの EKF の振動（14.）はこれで説明できる（NDT が逆の側の解を出し、それが次の初期値になる）。
  - 地図と Gazebo の座標の一定のずれは、どの停止位置でも x +41 mm、y −21 mm。
- EKF で確かめる（調整に使っていない録画 `spin360_w1_ekf2` の再生、Q とオドメトリの R は今のまま）：
  この R_ndt でスコア 1.04（1.02〜1.06、今の設定 1.00（0.94〜1.11））、定常の回転中の yaw 0.23°（今 0.19°）、
  angle_diff 0.20°（同じ）。オドメトリの R も R_eff（13.）にすると 1.26 に悪化。
  **（訂正）2 回だけの結果で、回数を増やすと悪い状態に入ることが多かった（17.）。**

![](dev_log_images/ndt_init_stops.png)

![](dev_log_images/qi_ekf_summary.png)

### 16. LiDAR の取付位置とオドメトリの倍率の推定

- 目的：実機でも使えるように、真値なしで取付位置と倍率を求める。
- 方法（`localization_tools/calib/estimate_calibration.py`）：NDT の LiDAR の姿勢と、倍率を掛ける前のオドメトリから求める。
  - omega の倍率：その場の旋回の区間の NDT の yaw の変化 / オドメトリの omega の積分
  - v の倍率：直進の区間の移動距離 / v の積分
  - 取付の x, y：旋回中は LiDAR が回転の中心のまわりを回るので、円を最小二乗で当てはめる
  - 取付の yaw：直進の向きと LiDAR の yaw の差
  - roll・pitch：止まっている間の NDT（床が水平と仮定）。z：地図の床の高さとの差（参考）
- 結果（`spin360_w1_ekf`・`spin360_w1_ekf2`・`stops_ekf`、旋回 16 区間・直進 3 区間）：

  | | 推定（真値なし） | 今の設定（Gazebo の URDF） |
  |---|---|---|
  | omega の倍率 | 0.9244 | 0.922（区間ごとの真値の比 0.913〜0.938） |
  | v の倍率 | 0.9998 | 1.0 |
  | 取付 x, y | −171.3 mm、−3.7 mm（±0.4 mm） | −170 mm、0 mm |
  | 取付 yaw・roll・pitch | +0.02°、−0.05°、+0.02° | 0、0、0 |
  | 取付 z（参考） | 1.175 m | 1.138 m（地図の床が 3.7 cm 低く出る） |

  omega の倍率は 0.5 rad/s の短い旋回（45°・90°）で 0.913〜0.939 とばらつき、1 rad/s の 1 周では 0.922〜0.925。

![](dev_log_images/calib.png)

### 17. R_ndt を gazebo.yaml に入れて確かめる

- やったこと：15. の R_ndt を `gazebo.yaml` の `ekf_localizer` と `robot_localization_adapter` に入れ（ユーザー指示）、
  調整に使っていない録画（`spin360_w1_ekf2`）を `gazebo.yaml` のまま再生した。
- 結果（スコアは今の設定の ekf_localizer との比）：

  | | 回数 | スコア | 定常の回転中の yaw | angle_diff 平均 |
  |---|---|---|---|---|
  | ekf_localizer、今までの R_ndt | 5 | 0.94〜1.11 | 0.20° | 0.21° |
  | ekf_localizer、新しい R_ndt | 8 | 1.02〜2.46（6 回が 1.6 以上） | 0.46°（0.22〜0.70） | 0.51° |
  | robot_localization、今までの R_ndt | 2 | 2.07〜2.23 | 0.53° | 0.74° |
  | robot_localization、新しい R_ndt | 2 | 1.89〜2.08（今までとの比 0.86〜0.96） | 0.49° | 0.60° |

- ekf_localizer は、新しい R_ndt だと NDT と EKF の振動（14.・15.）に入ることが多い。15. の 2 回はたまたま入らなかった。
  設定は 15. と同じ（違いは ekf_localizer では起動しない adapter の区間だけ）。robot_localization は少し良くなった。
- 決めたこと（ユーザー判断）：新しい R_ndt は robot_localization（`robot_localization_adapter`）だけに入れ、ekf_localizer は今までの値（`ekf.yaml`）のまま。commit・push 済み。
- **訂正（2026-10-12、22. で判明）**：robot_localization の 2 行は、どちらも同じ R_ndt（`robot_localization.yaml` の値）で動いていた。
  launch が env の上書きを `/**` の節で渡していたため、`robot_localization.yaml` のノード名の節（`robot_localization_adapter:`）が
  優先され、adapter の R_ndt は変わっていなかった（`ros2 param get` で確認）。「少し良くなった（0.86〜0.96）」は再生ごとのばらつき。
  2026-10-11 の robot_localization の調整（`batch1`〜`3`）の R_ndt の候補も同じ理由で効いていなかった。launch は 22. で直した。

![](dev_log_images/qg_summary.png)

### 18. ekf_localizer の予測を水平面の中点法（RK2）にする

- やったこと（ユーザー指示。`ekf_localizer` の humble を直接変更）：`src/ekf_core.cpp` の予測（`propagate`）とヤコビアン。
  - これまで：円弧の厳密積分（sinc の補正）。水平の速さ v cos(pitch)、z は −v sin(pitch) で動かす。
  - 今回：水平面を移動すると仮定し、x, y, yaw を中点法で積分する（yaw_m = yaw + omega dt / 2、x += v dt cos(yaw_m)、
    y += v dt sin(yaw_m)、yaw += omega dt）。roll, pitch による v, omega の分解はしない。z, roll, pitch は予測では動かさず Q のノイズだけ。
  - テストを直した（中点法の式、水平面の仮定、円弧の厳密解との差 v dt (1 − sinc(omega dt / 2))、坂で NDT が途切れても z が動かない）。
    30 本すべて通る。
- 結果（今の `gazebo.yaml` のまま、同じ録画の再生。スコアは前の式との比）：

  | | 確認用の録画 | 調整用の録画 | 動いている間の z 誤差の標準偏差（確認用 / 調整用） |
  |---|---|---|---|
  | 前の式 | 1.00（0.94〜1.11、3 回）・1.06（2 回） | 1.00（0.98〜1.02、2 回） | 4.1 / 4.1 mm |
  | 中点法 | 0.99（0.92〜1.10、4 回） | 0.95（0.94〜0.96、2 回） | 3.2 / 3.1 mm |

  - yaw・xy・angle_diff は同じ（Gazebo の床は水平なので cos(pitch) は 1 に近く、厳密な円弧との差は dt 0.05 s で 1e-4 程度）。
  - z は NDT の pitch のばらつきが予測に入らなくなった分だけ落ち着いた（最大のずれも 19 → 14 mm、28 → 22 mm）。
    前の式は停止のブレーキで車体が傾いた分を z の予測に入れていた（下の図の 17 s 付近）。
- ekf_localizer の commit（b2360c0）は 19. のあと GitHub の humble に push した。

![](dev_log_images/rk2_summary.png)

![](dev_log_images/rk2_timeseries.png)

### 19. ekf_localizer の NDT の観測を車両（base）の姿勢にする

- やったこと（ユーザー指示。humble を直接変更、6 成分を 1 回で更新する形をユーザーが選択）：
  - NDT の LiDAR の姿勢 z_L を取付で base の姿勢 z_B = T_L · T_BL⁻¹ に直して観測にする（h(x) は状態の先頭 6 成分、H = [I 0]）。
  - 観測ノイズは LiDAR の `R_ndt`（対角）を z_L → z_B のヤコビアンで伝播した J R_ndt Jᵀ（相関込みの 6×6。robot_localization の
    adapter と同じ）。LiDAR は base の 1.1 m 上にあるので、今の R_ndt（roll・pitch の σ 9.9°）では base の x, y の σ が約 22 cm、
    roll・pitch との相関が約 0.9 になる。
  - 4 段の更新（x/y/yaw・z・roll・pitch）とロックアウトをやめ、ゲートは 6 成分の `gate_ndt` 1 つ（既定 16.81 = χ²(6) の 99%。
    `ekf.yaml` は 1.0e5 で今までと同じく実質無効）。
  - テスト（31 本すべて通る）：base への変換が厳密、共分散の伝播が 20 万個の標本と一致、LiDAR の姿勢のまま更新したときとの差が
    更新量の 0.2 %（1 次で同じ）、1 成分が飛ぶと観測全体を棄却。
- 結果（今の `gazebo.yaml` のまま、同じ録画の再生。スコアは前の式との比）：

  | | 確認用の録画 | 調整用の録画 | z 誤差の標準偏差（確認用 / 調整用） |
  |---|---|---|---|
  | 前の式・LiDAR の姿勢で観測 | 1.00（3 回） | 1.00（2 回） | 4.1 / 4.1 mm |
  | 中点法・LiDAR の姿勢で観測（18.） | 0.99（0.92〜1.10、4 回） | 0.95（2 回） | 3.2 / 3.1 mm |
  | 中点法・base の姿勢で観測 | 1.02（0.95〜1.19、4 回） | 0.96（0.92〜0.99、2 回） | 3.4 / 2.5 mm |

  相関込みの共分散で 1 回で更新しているので、LiDAR の姿勢で観測していたときと同じ情報になり、結果も同じ程度。
- ekf_localizer の commit（b2360c0、be6fce8）は GitHub の humble に push した（ユーザー確認済み）。

![](dev_log_images/bobs_summary.png)

### 20. NDT のノードに入っていたころの EKF の動かし方を復活させる

- 当時（lidar_localization の fae635e）の EKF は、計算（予測・観測モデル）は今日の変更前の ekf_localizer とほぼ同じで、
  違いは動かし方：NDT と同じノードの中で、点群を受信した時刻（`time_source: wall`）を観測の時刻にし、届いた順に処理（巻き戻しなし）、
  更新のたびに事後推定値を配信、ゲート有効、Q・P_init が違う。
- やったこと（ユーザー指示：別のノードのまま、「受信時刻で届いた順に処理」と「更新のたびに事後推定値を配信」を復活。中点法・base の姿勢の観測は今のまま）：
  ekf_localizer に `time_source`（`stamp` 既定 / `receipt`）と `publish_trigger: update` を追加（既定の動きは変えない。commit 0fb1488、21. のあと push）。
- 結果（調整に使っていない録画 `spin360_w1_ekf2`、各 4 回。スコアは前の式との比）：

  | | スコア | 定常の回転中の yaw | angle_diff 平均 |
  |---|---|---|---|
  | 今（stamp + timer） | 1.02（0.95〜1.19） | 0.21° | 0.20° |
  | stamp + update | 0.94（0.91〜0.95） | 0.19° | 0.16° |
  | 当時の動かし方（receipt + update） | 6.9（6.6〜7.5） | 2.6° | 2.1° |

  - receipt では、`/ndt_pose` が点群の時刻から平均 56〜67 ms（最大約 0.8 s）遅れて届くので、その分遅れた時刻の観測になり、
    回転中（0.92 rad/s）に yaw が約 3° 回転と同じ向きに遅れる。当時は同じノードの中で、点群を受信した時刻（位置合わせの前）を使って
    いたのでこの遅れは無かった。別のノードではこの時刻が分からない。
  - update（更新のたびに事後推定値を配信）は、時刻を stamp にすると今より少し良く、ばらつきも小さい
    （オドメトリの時刻ごとに TF が出るので、NDT が点群の時刻で引く初期値が正確になると考えられる）。

![](dev_log_images/legacy_summary.png)

![](dev_log_images/legacy_timeseries.png)

### 21. receipt の NDT を点群の受信時刻にする、Gazebo を publish_trigger: update にする

- やったこと（ユーザー指示）：
  - `time_source: receipt` の NDT の観測の時刻を、その点群（`points_topic`）を受信した時刻にした（ekf_localizer が点群も受け取り、
    stamp ごとに受信時刻を覚える。NDT は計算の分遅れて届くので、点群の時刻まで巻き戻して入れる。commit 2739d6d。0fb1488 とともに GitHub の humble に push 済み）。
  - Gazebo（`gazebo.yaml`）の ekf_localizer を `publish_trigger: update` にした（時刻は stamp のまま。localization_bringup に push）。
- 結果（調整に使っていない録画）：

  | | 回数 | スコア | 定常の回転中の yaw |
  |---|---|---|---|
  | stamp + timer（変更前） | 4 | 1.02（0.95〜1.19） | 0.21° |
  | stamp + update（今の Gazebo） | 6 | 0.96（0.91〜1.02） | 0.19° |
  | receipt（NDT は点群の受信時刻）+ update | 4 | 1.03（0.99〜1.12） | 0.21° |
  | receipt（NDT は /ndt_pose の受信時刻）+ update（20.） | 4 | 6.9 | 2.6° |

  - 点群の受信時刻にすると、NDT の計算の遅れによる悪化がなくなり、stamp と同じ程度になる（Gazebo では点群の受信は stamp とほぼ同時）。
  - stamp + update は、同じ設定でも前回の 4 回（0.91〜0.95）と今回の 2 回（1.00〜1.02）で少し違う。6 回で見ると timer と同じか少し良く、
    ばらつきが小さい。

![](dev_log_images/receipt_summary.png)

### 22. ekf_localizer と robot_localization を様々な動きで比べる

- 目的：今の設定でどちらの推定器が優れているかを、いろいろな動きで確かめる（ユーザー指示）。
- やったこと：
  - Gazebo で 4 つの動きを録画した（`gazebo/drive_profile.py`）。既存の 2 つと合わせて 6 つ：
    - 加減速：0.5 → 1.0 → 1.5 m/s、急停止、急発進。約 16 m
    - 曲線：半径 1 m の 8 の字を v, omega 0.4 と 0.8 で。部屋に収まるよう、選択肢の例の半径 2 m から縮めた
    - スラローム：1 m/s、omega ±0.5 rad/s、周期 6 s
    - 後退：S 字に後退し、止まらずに前進・速い後退に切り替える
    - その場の回転：`spin360_w1_ekf2`
    - 13 か所で止まる走行：`stops_ekf`
  - 同じ録画を推定器ごとに 4 回ずつ再生した（`eval/compare_run.py`。ユーザー判断で「同じ録画を再生」）。誤差は 2 通りで測った（ユーザー判断で両方）：
    - `/ekf_pose` の stamp の時刻の真値との差（推定そのものの精度）
    - 実時間の誤差：100 Hz の各時刻に、その時点で受信済みの最新の `/ekf_pose` とその時刻の真値との差（MATLAB が使う値）
  - **途中で、launch が env の上書きを robot_localization の adapter に渡せていなかったことが分かった**（17. の訂正）。
    `gazebo.yaml` の adapter の R_ndt も `publish_trigger` も効いていなかった。launch を、上書きをノード名の節の一時 yaml にして
    渡すように直した（`_scoped`。`ros2 param get` で全ノードの値を確認、合成データテストも通る。commit 8e72fd5、23. で push）。
  - robot_localization は 3 つの条件で流した（ユーザー判断で 2 つ目・3 つ目を追加）：
    - 「RL」：R_ndt が ekf_localizer と同じ。launch を直す前に実際に動いていた設定
    - 「RL 小 R_ndt」：`gazebo.yaml` の R_ndt（止まった状態で測った小さい値）。launch を直して初めて効く
    - 「RL 小 R_ndt + timer」（参考）：/ekf_pose を timer（50 Hz、現在時刻まで予測）で出す
- 結果（各 4 回の平均。単位は deg・mm・ms。幅は図）：

  | 動き | 条件 | yaw 平均 | 切り替え時の yaw | z 平均 | roll/pitch 平均 | xy 最大 | 実時間 yaw 平均 | 実時間 切り替え時の yaw | 推定の古さ |
  |---|---|---|---|---|---|---|---|---|---|
  | 加減速 | ekf_localizer | 0.07 | 0.70 | 4 | 0.15 | 57 | 0.07 | 0.72 | 15 |
  | | RL | 0.07 | 0.65 | 3 | 0.14 | 62 | 0.08 | 0.76 | 73 |
  | | RL 小 R_ndt | 0.09 | 0.67 | 3 | 0.07 | 64 | 0.10 | 0.80 | 73 |
  | | RL 小 R_ndt + timer | 0.10 | 0.75 | 3 | 0.08 | 69 | 0.11 | 0.77 | 15 |
  | 曲線 | ekf_localizer | 0.13 | 0.95 | 3 | 0.10 | 73 | 0.27 | 1.34 | 15 |
  | | RL | 0.28 | 0.95 | 4 | 0.11 | 78 | 1.36 | 3.79 | 71 |
  | | RL 小 R_ndt | 0.39 | 1.00 | 5 | 0.07 | 100 | 1.40 | 3.79 | 71 |
  | | RL 小 R_ndt + timer | 0.27 | 0.97 | 4 | 0.07 | 94 | 0.39 | 1.40 | 15 |
  | スラローム | ekf_localizer | 0.10 | 0.68 | 2 | 0.11 | 82 | 0.18 | 0.76 | 15 |
  | | RL | 0.20 | 0.57 | 2 | 0.09 | 82 | 0.76 | 0.95 | 71 |
  | | RL 小 R_ndt | 0.24 | 0.73 | 3 | 0.07 | 83 | 0.81 | 1.09 | 72 |
  | | RL 小 R_ndt + timer | 0.19 | 0.84 | 3 | 0.07 | 103 | 0.23 | 0.90 | 15 |
  | 後退 | ekf_localizer | 0.13 | 1.12 | 4 | 0.11 | 73 | 0.17 | 1.26 | 15 |
  | | RL | 0.16 | 0.90 | 5 | 0.12 | 92 | 0.46 | 1.78 | 72 |
  | | RL 小 R_ndt | 0.17 | 0.93 | 4 | 0.08 | 80 | 0.47 | 1.83 | 72 |
  | | RL 小 R_ndt + timer | 0.13 | 1.09 | 4 | 0.08 | 85 | 0.16 | 1.25 | 15 |
  | その場の回転 | ekf_localizer | 0.21 | 2.40 | 7 | 0.13 | 77 | 0.61 | 3.03 | 15 |
  | | RL | 0.46 | 1.88 | 10 | 0.21 | 68 | 2.68 | 6.15 | 73 |
  | | RL 小 R_ndt | 0.87 | 2.24 | 23 | 0.20 | 91 | 2.72 | 6.42 | 73 |
  | | RL 小 R_ndt + timer | 0.77 | 2.98 | 21 | 0.19 | 90 | 0.96 | 3.55 | 15 |
  | 13 か所で止まる | ekf_localizer | 0.13 | 0.57 | 5 | 0.11 | 64 | 0.21 | 0.85 | 15 |
  | | RL | 0.18 | 0.52 | 6 | 0.11 | 63 | 0.56 | 2.70 | 74 |
  | | RL 小 R_ndt | 0.62 | 1.15 | 13 | 0.16 | 77 | 0.93 | 3.20 | 74 |
  | | RL 小 R_ndt + timer | 0.59 | 1.05 | 13 | 0.16 | 76 | 0.61 | 1.29 | 15 |

  - **今の設定どうしでは ekf_localizer のほうが良い**。
    - yaw・z の平均は全部の動きで同じか小さい（曲線 0.13 対 0.28°、回転 0.21 対 0.46°）。時間推移も滑らかで、RL は回転中・速い円で
      xy・z・pitch・yaw が点群ごとにばたつく。
    - 実時間では差がさらに大きい（回転 0.61 対 2.68°）。RL の `/ekf_pose`（cloud）は点群ごとに 10 Hz で、使える推定が平均 72 ms 古い。
      ekf_localizer（update）は 15 ms。
  - RL が良いのは、指令が変わる瞬間の yaw の跳ねだけ（回転 1.88 対 2.40°、後退 0.90 対 1.12°、スラローム 0.57 対 0.68°）。
    ekf_localizer の跳ねが大きい原因は未確認（omega の Q が 10 と大きく、滑ったオドメトリに付いていく可能性がある）。
    ただし RL（cloud）は 10 Hz の値の最大なので、短い跳ねを取り逃がしている可能性がある。23. で 50 Hz（timer）にすると、
    この差はほぼなくなった。
  - **小さい R_ndt は RL を悪くする**。roll/pitch は小さくなる（0.07〜0.08°）が、回転と停止で NDT と振動して yaw・z が大きくなる
    （回転 yaw 0.46 → 0.87°、z 10 → 23 mm。yaw が点群ごとに ±2° で交互に振れる）。15.・17. の ekf_localizer と同じ現象。
  - timer にすると RL の実時間の誤差は ekf_localizer に近づく（曲線 1.40 → 0.39°。ekf_localizer は 0.27°）。stamp の時刻の誤差は
    cloud と同程度。
  - xy の平均（表に無し）はどれも 34〜56 mm で、大部分は地図と Gazebo の座標のずれ。このずれは場所で変わり、直進 16 m で
    x +40 → 0 mm になる。止まっていても同じで、どの推定器でも出る。開始位置の近く（回転・停止）でこのずれを引くと
    ekf_localizer 3 mm、RL 12・3 mm、RL 小 R_ndt 30・21 mm。

![](dev_log_images/compare_paths.png)

![](dev_log_images/compare_summary.png)

![](dev_log_images/compare_series_spin.png)

![](dev_log_images/compare_series_curve.png)

![](dev_log_images/compare_series_reverse.png)

## 2026-10-13

### 23. robot_localization の設定を決め直し、確かめる

- 決めたこと（ユーザー判断、22. を受けて）：
  - launch の修正を commit・push する。
  - `gazebo.yaml` から adapter の小さい R_ndt を外す（`robot_localization.yaml` の値。ekf_localizer と同じ）。
  - adapter の `publish_trigger` の既定を `timer` にする（`robot_localization.yaml`。実機も timer になる。実機では未確認）。
  - 評価ツールが、env の空の節（`robot_localization_adapter:` にコメントだけ）で落ちたので直した。
  - localization_bringup の `robot_localization` ブランチに commit（8e72fd5：launch、793998b：設定）し、GitHub に push した。
- 確かめたこと：変えたあとの設定のまま、22. と同じ 6 つの動きを 4 回ずつ再生した（`ros2 param get` で timer・R_ndt を確認）。

  | 動き | 推定器 | yaw 平均 | 切り替え時の yaw | z 平均 | roll/pitch 平均 | xy 最大 | 実時間 yaw 平均 | 実時間 切り替え時の yaw |
  |---|---|---|---|---|---|---|---|---|
  | 加減速 | ekf_localizer | 0.07 | 0.70 | 4 | 0.15 | 57 | 0.07 | 0.72 |
  | | RL（新しい既定） | 0.06 | 0.66 | 3 | 0.13 | 65 | 0.07 | 0.68 |
  | 曲線 | ekf_localizer | 0.13 | 0.95 | 3 | 0.10 | 73 | 0.27 | 1.34 |
  | | RL（新しい既定） | 0.16 | 0.99 | 4 | 0.11 | 79 | 0.32 | 1.46 |
  | スラローム | ekf_localizer | 0.10 | 0.68 | 2 | 0.11 | 82 | 0.18 | 0.76 |
  | | RL（新しい既定） | 0.11 | 0.72 | 2 | 0.09 | 76 | 0.16 | 0.79 |
  | 後退 | ekf_localizer | 0.13 | 1.12 | 4 | 0.11 | 73 | 0.17 | 1.26 |
  | | RL（新しい既定） | 0.11 | 1.09 | 4 | 0.11 | 79 | 0.14 | 1.25 |
  | その場の回転 | ekf_localizer | 0.21 | 2.40 | 7 | 0.13 | 77 | 0.61 | 3.03 |
  | | RL（新しい既定） | 0.32 | 2.74 | 10 | 0.20 | 109 | 0.75 | 3.38 |
  | 13 か所で止まる | ekf_localizer | 0.13 | 0.57 | 5 | 0.11 | 64 | 0.21 | 0.85 |
  | | RL（新しい既定） | 0.12 | 0.49 | 6 | 0.11 | 65 | 0.17 | 0.76 |

  （単位 deg・mm。推定の古さはどちらも 15 ms）

  - timer にすると、stamp の時刻の誤差も cloud より小さくなった（曲線の yaw 0.28 → 0.16°、回転 0.46 → 0.32°）。cloud は点群の
    stamp の時刻の TF を引いて作るので、その時刻の TF の補間などの誤差が乗っていたと考えられる（未確認）。
  - **ekf_localizer と robot_localization は、加減速・スラローム・後退・停止ではほぼ同じ**。ekf_localizer がはっきり良いのは
    その場の回転（yaw 0.21 対 0.32°、z 7 対 10 mm、roll/pitch 0.13 対 0.20°）で、曲線も少し良い（yaw 0.13 対 0.16°）。
  - 切り替え時の yaw の跳ねは、50 Hz で比べるとほぼ同じ（回転は ekf_localizer のほうが小さい）。22. で RL（cloud）が小さかったのは、
    10 Hz の値で跳ねを取り逃がしていた分が大きいと考えられる。
  - robot_localization は回転の 4 回中 1 回で、roll −2.3°・pitch −1.9°（LiDAR の xy 183 mm）に一瞬（約 60 ms）跳ねた。
    **訂正**：初めは「NDT の外れ値を取り込んだ（ゲートが無い）」と書いたが、誤り。
    - その回の NDT の roll/pitch の誤差は最大 0.92° で外れ値ではなく、跳ねはどちらの観測よりも大きい。
    - ekf_localizer のゲートも実質無効（`gate_ndt` 1e5）なので、ゲートの差でもない。
    - その時刻には 2 ms 違いの点群の組があり、NDT が 2 つの解（1 つは z −7 cm、pitch −0.7°）を出していた。Gazebo の録画には
      1〜3 ms 違いの組が 12 ある。ただし、ほかの組の直後に roll/pitch が大きくなる傾向は無いので、原因は未確認。

![](dev_log_images/compare_final.png)

### 24. ekf_localizer に odom_noise_alpha（速さに応じたオドメトリの R）を与えて確かめる

- 目的：オドメトリの R を速さに応じて大きくすると良くなるか（ユーザー指示）。前回（2026-10-11）は移動平均 0.2 s のころの録画だった。
- やったこと：
  - 真値なしで、指令が一定の区間のオドメトリの残差を見た。σ_v は v（0.5〜1.5 m/s）によらず約 0.0001 m/s。σ_ω は |ω| とともに増える
    （0.4 rad/s で 0.002〜0.003、1 rad/s で 0.011 rad/s）。どちらも今の `R_odom`（σ 0.05 m/s、0.071 rad/s）よりずっと小さく、
    当てはめると alpha（ω²→R_ω）は約 1e-4 で効果は出ない見込み。
  - そこで、R が速さではっきり変わる大きさの格子で確かめた（ユーザー判断）。並びは [v²→R_v, ω²→R_v, v²→R_ω, ω²→R_ω]：
    - [0, 0, 0, 0.005]：1 rad/s で R_ω が 2 倍
    - [0, 0, 0, 0.05]：1 rad/s で R_ω が 11 倍
    - [0.005, 0, 0, 0]：1 m/s で R_v が 3 倍
    - [0.005, 0, 0, 0.005]：両方
  - 録画は左右 1 周 + 前進（`spin360_w1_ekf2`）。今の設定（alpha 0）も一緒に流し、どれも 4 回ずつ（ユーザー判断：まず 1 つの動きで）。
  - **最初の再生は無効だった**：
    - 23. の launch の修正（`_scoped`）が `[0, 0, 0, 0.005]` のような整数と小数の混ざったリストをそのまま yaml に書いていた。
      rcl がそれを読めず、`odom_covariance` が起動しなかった（オドメトリなしで動いていた）。
    - 小数にそろえるように直した（localization_bringup 1580e55、未 push）。
    - 再生の評価は、ノードが途中で落ちた回をエラーにするようにした（`tune_run.py`）。
- 結果（4 回の平均（幅）。単位 deg・mm）：

  | alpha | yaw 平均 | 切り替え時の yaw（4 か所の平均） | 回転開始 | 反転 | 回転→前進 | 停止 | z 平均 | 実時間 yaw |
  |---|---|---|---|---|---|---|---|---|
  | 0（今） | 0.22（0.20〜0.24） | 2.37（2.29〜2.40） | 0.78 | 1.93 | 3.90 | 2.87（2.53〜3.00） | 7.4 | 0.60 |
  | ω²→R_ω 0.005 | 0.23（0.22〜0.24） | 2.44（2.41〜2.52） | 0.78 | 1.93 | 3.92 | 3.11（2.99〜3.45） | 7.0 | 0.62 |
  | ω²→R_ω 0.05 | 0.23（0.21〜0.25） | 2.49（2.39〜2.56） | 0.83 | 1.91 | 4.02 | 3.19（2.97〜3.42） | 6.9 | 0.63 |
  | v²→R_v 0.005 | 0.23（0.21〜0.25） | 2.47（2.46〜2.47） | 0.77 | 1.93 | 3.66 | 3.50（3.49〜3.50） | 7.2 | 0.62 |
  | 両方 0.005 | 0.24（0.22〜0.26） | 2.40（2.34〜2.47） | 0.78 | 1.92 | 3.68 | 3.24（2.99〜3.50） | 6.7 | 0.62 |

  - **どの候補も今（alpha 0）より良くならない**。yaw の平均は 0.01〜0.02° 大きく、切り替え時の yaw も同じか少し大きい。
  - v に応じた R は、回転→前進の跳ねを 3.90 → 3.66° に小さくするが、停止の跳ねを 2.87 → 3.50° に大きくする（4 回とも同じ向き）。
  - ω に応じた R の効果が小さいのは、ekf_localizer の omega の Q が 10 と大きいためと考えられる（未確認）。1 周期（20 ms）の予測で
    omega の分散が約 0.2 増えるので、R_ω を 11 倍（0.055）にしてもカルマンゲインは 0.97 → 0.78 で、omega はほぼオドメトリに従う。
  - `gazebo.yaml` は alpha 0 のまま。
  - 時間推移（各候補の中央に近い回）：
    - omega の推定値は、どの候補もほとんど重なる。
    - 回転→前進では、オドメトリの omega が車体より先に 0 になる。停止では、車体がブレーキで −0.45 rad/s 向きを変えるのに、
      オドメトリは逆向きに +0.4 rad/s 振れる。推定はどちらもオドメトリに付いていくので、yaw が 3〜4° 跳ねる（どの候補でも同じ）。
    - 跳ねたあと戻るまでの形は回ごとに違い（NDT の更新のたび段になって戻る）、候補による差より大きい。
    - v に応じた R（両方 0.005）は、前進の立ち上がりで v の推定が少し遅れる。

![](dev_log_images/alpha_spin.png)

![](dev_log_images/alpha_spin_series.png)

![](dev_log_images/alpha_spin_zoom.png)

- オドメトリの大きさと R（`plot/plot_odom_r.py`。6 つの録画の、指令が一定の区間ごと）：
  - 真値との差の 2 乗平均は、|ω| とともに増える（0.4〜0.5 rad/s で 3e-5〜1.5e-4、1 rad/s で 5〜6e-4 (rad/s)²）。|v| とも増える
    （0.5 m/s で 0.5〜3e-5、1.5 m/s で 1〜1.5e-4 (m/s)²）。ω² の係数にすると約 5e-4、v² では 5e-5〜1e-4 で、試した alpha（0.005）の
    1/10〜1/100。
  - 真値なしの残差の分散は、さらに 1〜2 桁小さい（一定のずれ・ゆっくりした誤差は局所 1 次式に吸収される）。
  - どれも今の `R_odom`（2.5e-3、5e-3）より 1〜2 桁小さい。区間は指令の変化の 0.5 s 後からなので、速度が変わる瞬間の誤差
    （滑り。停止では omega が逆向き）は入っていない。今の `R_odom` が大きいのは、主にこの瞬間の分を受け持っていると考えられる。
  - 区間の始まりは、オドメトリが指令の変化の半分まで応答した時刻から数えた（後退の録画では最初の指令から 0.7 s 遅れて動き出し、
    加速の途中が入って外れ値になっていた）。

![](dev_log_images/odom_r.png)

### 25. R_odom をほぼ 0 にして odom_noise_alpha を確かめ直す

- 目的：24. は基準の `R_odom`（2.5e-3、5e-3）に alpha の項を足したので、R は今より大きくなる方向だけだった。基準をほぼ 0 にして、
  R がほぼ alpha の項だけで決まる場合を確かめる（ユーザー指示）。
- やったこと：
  - `R_odom` = [1e-6, 1e-6]（σ 1 mm/s、0.001 rad/s）にして、24. と同じ 4 つの alpha を、左右 1 周 + 前進（`spin360_w1_ekf2`）で 4 回ずつ流した。
  - ちょうど 0 にしないのは、ekf_localizer がメッセージの共分散が正でないと `ekf.yaml` の `R_odom`（2.5e-3）に戻すため
    （止まっているとき R が 0 になり、逆に大きい R になる）。
  - 参考に「`R_odom` ほぼ 0、alpha 0」と今の設定も同じ時間帯に 4 回ずつ流した。
- 結果（4 回の平均（幅）。単位 deg・mm）：

  | 条件 | yaw 平均 | 切り替え時の yaw | 回転開始 | 反転 | 回転→前進 | 停止 | z 平均 | 実時間 yaw |
  |---|---|---|---|---|---|---|---|---|
  | 今（`R_odom` 既定、alpha 0） | 0.22（0.21〜0.23） | 2.40（2.40〜2.40） | 0.77 | 1.93 | 3.90 | 3.00（3.00〜3.01） | 7.3 | 0.61 |
  | `R_odom` 1e-6、alpha 0 | 0.22（0.21〜0.23） | 2.41（2.40〜2.41） | 0.77 | 1.96 | 3.91 | 3.00（2.98〜3.00） | 7.0 | 0.61 |
  | `R_odom` 1e-6、ω² 0.005 | 0.21（0.20〜0.22） | 2.42（2.41〜2.45） | 0.78 | 1.96 | 3.93 | 3.00（2.99〜3.00） | 7.5 | 0.61 |
  | `R_odom` 1e-6、ω² 0.05 | 0.25（0.24〜0.26） | 2.51（2.39〜2.57） | 0.84 | 1.87 | 4.03 | 3.32（2.97〜3.47） | 7.0 | 0.63 |
  | `R_odom` 1e-6、v² 0.005 | 0.22（0.21〜0.25） | 2.47（2.46〜2.50） | 0.78 | 1.98 | 3.65 | 3.47（3.46〜3.50） | 6.5 | 0.62 |
  | `R_odom` 1e-6、両方 0.005 | 0.25（0.24〜0.27） | 2.47（2.47〜2.47） | 0.78 | 1.92 | 3.68 | 3.49（3.47〜3.51） | 7.3 | 0.64 |

  - **`R_odom` をほぼ 0 にしても、yaw はほとんど変わらない**。alpha 0 でも今の設定と同じで、alpha の各候補も 24.（基準 `R_odom` 既定）
    とほぼ同じ値・同じ傾向（v に応じた R は回転→前進 3.90 → 3.65° と小さく、停止 3.00 → 3.47° と大きく。ω² 0.05 は少し悪い）。
  - 理由（計算。ekf_localizer の Q はスペクトル密度で、50 Hz のオドメトリの間に Q·dt 増える）：
    - omega：Q 10 で 1 周期に分散が 0.2 増えるので、定常のカルマンゲインは `R_odom` 5e-3 で 0.976、1e-6 でほぼ 1。
      どちらでも omega はオドメトリにほぼそのまま従う。
    - v：Q 0.05 で 1 周期に 0.001 増えるので、ゲインは 2.5e-3 で 0.46、1e-6 でほぼ 1。v の推定は変わる（拡大図で前進の立ち上がりが
      オドメトリどおりに一気に上がる）が、その場の回転の yaw にはほとんど効かない。
  - yaw の跳ねは、速度が変わる瞬間のオドメトリの omega の誤差（回転→前進で先に 0、停止で逆向き）にそのまま付いていくことで起きる。
    速さ（v², ω²）に応じた R は、この瞬間に大きくならない（停止の瞬間の |ω| は小さい）ので、跳ねを抑えられない。
  - `gazebo.yaml` は変えていない。

![](dev_log_images/alpha_r0_spin.png)

![](dev_log_images/alpha_r0_spin_zoom.png)

### 26. 録画（bag）を Gazebo と実機で分け、録画ごとに情報を付ける

- 目的：録画が実機か Gazebo か分かるようにする（ユーザー指示。分け方はフォルダ、情報ファイルも付ける）。
- やったこと：
  - `localizer_rl:/root/bags` を `gazebo/`（Gazebo の録画 19 本と phases）・`gazebo/tune/`（その再生の出力 443 本）・`real/`・`real/tune/`
    （実機用。まだ空）に分けた。`/root/bags` に混ざっていた古い図 16 個は `/root/fig_old_from_bags` に移した（消していない）。
  - 置き場所を `localization_tools/eval/bag_paths.py` にまとめ、再生の出力は入力の録画と同じ側の `tune/` に置くようにした。
    結果の行に出力の bag のパス（`out_bag`）を残す。バッチの設定・描き直しのスクリプトなどのパスも書き換えた。
  - `eval/bag_info.py`：各録画の隣に `<名前>_info.yaml` を書く。中身は次のとおり。
    - Gazebo か実機か・録画日時・長さ・大きさ
    - 走らせ方・用途・メモ
    - 録画したときの推定器（出力のトピックから）
    - Gazebo のオドメトリの移動平均：車輪の角速度（`/wheelchair/joint_states`）から計算した omega（直進だけなら v）に
      1 個・10 個の平均を掛け、`/wheelchair/odom` に近いほう
    - omega の真値との比：普段は滑りで 1.06〜1.10。`wheel_separation_multiplier` 1.085 を試した `spin360_mult_rl` は 0.98
  - `run_gazebo_test.sh` は `gazebo/` に録り、録画のあとで情報ファイルを書く（用途は環境変数 `PURPOSE`）。
- 確かめたこと：
  - 移動平均の判定は、分かっている録画で合っていた（移動平均 1 にした後の録画は 1、その前は 10、`make_window_bag.py` で作った
    `spin360_w1_as_w10` は 10）。`joint_states` を録っていない 2026-10-11 の録画は判定できないので、移動平均を 1 にした
    （2026-10-12 00:08〜01:13）より前の録画として 10 と書き、理由をメモに残した。
  - 既存の結果（`results_compare.jsonl`・`results_alpha.jsonl`）を新しい場所の bag から計算し直して同じ値、再生 1 回の出力が
    `gazebo/tune/` に入ること、`results/` の図を全部描き直せることを確かめた。

  | 録画 | 録画日時 | 移動平均 | omega / 真値 | 録画時の推定器 | 用途 |
  |---|---|---|---|---|---|
  | `drive_accel`・`drive_curve`・`drive_slalom`・`drive_reverse` | 10-12 18:10〜18:21 | 1 | 1.06〜1.10 | ekf_localizer | 推定器の比較（22・23） |
  | `spin360_w1_ekf` / `spin360_w1_ekf2` | 10-12 01:13 / 02:23 | 1 | 1.07 | ekf_localizer | 調整用 / 確認用 |
  | `spin360_w1_as_w10` | （`spin360_w1_ekf` から作成） | 10 | 1.06 | なし | 移動平均 1 と 10 の比較（12） |
  | `stops_ekf` | 10-12 03:38 | 1 | 1.08 | ekf_localizer | NDT の R（15）など |
  | `spin360_js_ekf`・`spin360_js_rl` | 10-11 23:49〜10-12 00:07 | 10 | 1.06 | 両方 | 車輪の角速度からのオドメトリ |
  | `spin360_mult_rl` | 10-11 23:01 | 10 | 0.98 | robot_localization | Gazebo の multiplier 1.085 を一時的に試した |
  | `spin360_scale_rl` | 10-11 23:13 | 10 | 1.06 | robot_localization | 推定側の odom_scale（名前からの推測） |
  | `spin360_ekf`・`spin360_rl_base`・`spin360_rl_tuned`・`spin360_ndt_only` | 10-11 19:00〜20:05 | 10 | 1.06 | 各推定器 | 2026-10-11 の調整・比較 |
  | `spin_ekf_localizer`・`spin_robot_localization` | 10-11 18:44〜18:46 | 10 | 1.06 | 各推定器 | 最初の比較（旧版の走らせ方、約 328°） |
  | `live_rl` | 10-11 17:47 | 10 | 1.07 | robot_localization | Gazebo の実走行（26 m） |

  （移動平均 10 の行のうち `spin360_js_*`・`spin360_w1_as_w10` は録画から判定、それ以外は録画日からの推定）

### 27. テスト走行と録画を Gazebo・実機共通にする

- 目的（ユーザー指示）：実機（ラズパイは `acsl-tcu/project_whill`）から必要なトピックを録り、テスト走行と録画を実機・Gazebo の
  両方でできるようにする。置き場所は `localization_tools`（GitHub で管理する）。
- 実機のトピック（project_whill を読んだ。実機では未確認）：
  - whill_driver（`/Drp5_whill_blue/whill_node/`）：`cmd_vel` を受け、左右輪の速度 `motor_speed_ts`・角度 `motor_angle_ts`・
    ジョイスティック `joy_ts`・`speed_mode`・バッテリーを 50 Hz で出す。指令が 1 s 途切れると止まり、ジョイスティックの操作が優先。
  - VLP-16：`/velodyne_points`（**20 Hz**）。
  - RTK-GNSS：`/fix` など。
  - これらと自己位置推定の出力を `drive/config/real.yaml` の録画するトピックにした。
- 作ったもの（`localization_tools/drive/`）：
  - `drive_test.py`：`profiles.yaml` の動き（spin・stops・accel・curve・slalom・reverse）を走らせる。速さは上限に対する割合で、
    直進は距離・旋回は角度・円は半径で決めるので、上限を変えても形・大きさは同じ。
  - `config/gazebo.yaml`・`config/real.yaml`：速さの上限（実機の既定は v 0.5・後退 0.3 m/s・ω 0.5 rad/s。ユーザー指示）、走ってよい範囲
    （両方とも出発時の車体の中心を基準に前 10 m・後ろ 1 m・左右 2 m。ユーザー指示）、指令・姿勢・ジョイスティック・録画のトピック。
  - `run_test.sh gazebo|real <動き> <bag 名>`：Gazebo は起動し直して推定器も起動、実機は推定・whill_driver・LiDAR を確かめてから録る。
    録画は `/root/bags/<target>/` と `_phases.txt`・`_info.yaml`。
  - 安全：
    - 走る前に、計算した軌跡が範囲に収まるか確かめる。
    - 走行中は次のどれかで 0 の指令を出して止める：範囲外、姿勢（実機は `/ekf_pose` を取付で車体に直したもの）が 0.5 s 来ない、
      ジョイスティック、時計の停止、区間 60 s、Ctrl-C・SIGTERM。
    - 実機は計画を表示して `yes` で走り出す。
  - `config/real_in_gazebo.yaml`：実機の設定（上限・`/ekf_pose`・ジョイスティック）を Gazebo で試す予行演習用。
  - 旧版の Gazebo 専用の走行（`gazebo/`）は置き換えた。動きの大きさが変わったので、これまでの録画（`drive_*`・`spin360_*` など）とは
    同じ動きではない。
- 確かめたこと（Gazebo）：
  - 6 つの動きを録画（`test_<動き>`）し、どれも最後まで走って範囲に収まった。いちばん近いのは 8 の字で横に ±1.68 m
    （滑りで半径 0.75 → 0.83 m）。角度は指令どおり（360°・45°・90° とも ±0.5° 以内）。
  - 予行演習（実機の設定）：
    - 後退は最後まで走った。
    - ジョイスティックの入力、推定を止める（0.50 s）、Gazebo を止める（0.51 s）、Ctrl-C で、どれも止まった。
    - Ctrl-C のあと 0 の指令が 25 回出ていることを録画で確かめた。
  - 予行演習で見つけて直した不具合：
    - rclpy が Ctrl-C を処理して通信を先に閉じ、0 の指令を送れていなかった。
    - sim time の時計が止まると、姿勢の古さも区間の時間も進まず止まれなかった。壁時計でも測るようにした。
    - 時計が動き出す前に届いた古い姿勢（transient_local）で、走り出した直後に止まっていた。
  - オドメトリの移動平均の判定は、短い・遅い録画では 1 と 10 の区別がつかないので unknown にするようにした。
- `localization_tools` を GitHub（`MaeharaTakumi/localization_tools`、Public。ユーザー判断）に作って push した。

![](dev_log_images/drive_paths_gazebo.png)

### 28. 実機の車椅子の色を選べるようにし、録画するトピックを絞る

- 車椅子のホスト名を調べた。project_whill のリポジトリにはホスト名が無い（名前空間はラズパイの `${HOSTNAME}`）。
  - MATLAB（`Project-SIP/main` の `ROS2CommManager.m`）は `Drp5_whill_red`・`Drp5_whill_white` の 2 台（`main.m` は white、`main_split.m` は red）。
  - こちらの `real.yaml`・whill_odometry の `config/odometry.yaml`・テスト走行の設定は `blue`、whill_odometry のコードの既定と
    `docs/node_graph.md` は `red` と、食い違っていた。
  - MATLAB は実機でも点群に `/velodyne_points` を使っていた（名前空間なしの想定と合う）。
- やったこと（ユーザー指示：blue・red・white すべて使えるようにする）：
  - 自己位置推定：launch の引数 `whill:=<色>`。`real.yaml` の `topics.motor_speed` を `/{whill}/whill_node/motor_speed_ts` にし、
    既定は `whill: blue`（localization_bringup 24da42d）。`ros2 param get` で、whill_odometry が色ごとのトピックを読むことと、
    違う色で止まることを確かめた。Gazebo の環境は変わらない。
  - テスト走行：`WHILL=<色>`（`drive_test.py --whill`）。`run_test.sh real` は、選んだ色の `cmd_vel` を受けるノードが無ければ、
    見つかった車椅子を表示して止める（localization_tools e9bb183）。
  - 録画から `motor_angle_ts`・`joy_ts`・`speed_mode`・GNSS を外した（ユーザー指示）。録るのは点群・`motor_speed_ts`・`cmd_vel`・
    バッテリーと推定の出力。`joy_ts` は走行中の監視（ジョイスティックで止める）には引き続き使う。

### 29. Docker の定義を更新し、録画と図を ros2_ws の下へ移す

- やったこと（ユーザー指示）：
  - `../localizer_rl_docker` の Dockerfile（b1fe0da。まだ再ビルドしていない）：
    - `BRINGUP_BRANCH` の既定を `robot_localization` に
    - `localization_tools` を `/root/localization_tools` に clone（`TOOLS_BRANCH`、既定 `main`）
    - 録画と図の置き場所 `/root/ros2_ws/bags/{gazebo,real}/tune`・`/root/ros2_ws/fig` を作り、`COLCON_IGNORE` を置く
    - `localization` コマンドで車椅子の色を `WHILL=<色>` で渡せるようにした（今のコンテナの `.bash_aliases` にも入れた）
    - `docker build --check` で書き方を確かめた（問題なし）
  - 今のコンテナの `/root/bags`（4.1 GB）・`/root/fig` を `/root/ros2_ws/bags`・`/root/ros2_ws/fig` へ、古い図を `/root/ros2_ws/fig_old` へ移した。
    ツールの既定のパス、結果の jsonl の `out_bag`、バッチの設定も書き換えた（localization_tools 2 commit）。
- 確かめたこと：
  - 録画の一覧・再生の出力の評価が新しい場所で動く。
  - colcon は録画のディレクトリを探さない（ビルド 0.2 秒、パッケージ数は同じ）。
- 地図も `ros2_ws` の下にそろえた（ユーザー指示。localizer_rl_docker fe964c5）：地図は前から `/root/ros2_ws/map` にあったが、
  `savemap` の保存先と `localization` の地図選択は `/root/map` だった。どちらも `/root/ros2_ws/map` にし、Dockerfile でフォルダを作る。
- 注意：`ros2_ws` もコンテナの中なので、コンテナを作り直すと地図・録画・図は消える。作り直す前に `docker cp` でホストへ退避する。
  使っている地図 `SC10_4_0.05.pcd` はコンテナにしかない（イメージにも入らない）。

## 2026-10-14

### 30. イメージを再ビルドし、コンテナを作り直す

- やったこと（ユーザー指示。ROS 2 は必ず Gazebo 用＝LAN に出ない設定にする。退避先は workspace）：
  - 地図・録画・図・古い図（1,551 ファイル、4.4 GB）と小さい設定（`.ssh/known_hosts`・`.gitconfig`・履歴・RViz など）を
    `workspace/localizer_rl_backup_20261014/` に `docker cp` で退避した。ファイルのパスと大きさが全部一致、地図のハッシュも一致。
    `.vscode-server`（688 MB）は VS Code が入れ直すので除いた。
  - 前のイメージに `localizer_rl:20261011` を付けて残し、`docker compose build`（localizer_rl_docker fe964c5）→ `docker compose up -d` で作り直した。
    新しいイメージ：9 パッケージのビルド成功、localization_bringup は robot_localization（24da42d）、ekf_localizer は 2739d6d、
    localization_tools は main、`.bashrc` の通信設定は Gazebo 用。
  - 地図・録画・図を戻し（パスと大きさが一致）、履歴・RViz の設定・`known_hosts` を戻した。
- 確かめたこと：
  - **通信が LAN に出ない**：コンテナで talker・listener を動かし、ホストから見た。
    - DDS（ROS_DOMAIN_ID 11 のポート 10150 番台）のソケットは `127.0.0.1` だけ。
    - ノードの UDP のソケットは、送信用も含めて全部 `127.0.0.1`。TCP は無し。
    - 有線・無線の LAN で DDS のマルチキャスト（239.255.0.1）に参加していない。
  - robot_localization の合成データのテストが通った。表示は、timer の既定に合わせて直した。
  - Gazebo のテスト走行と録画（`rebuild_check_spin`）が最後まで動き、推定も作り直す前と同じ程度だった
    （yaw 平均 0.26°、作り直す前の `test_spin` は 0.28°）。

### 31. コンテナ名を test_maehara にする

- やったこと（ユーザー指示）：
  - 動いているコンテナを `docker rename localizer_rl test_maehara` で名前だけ変えた（作り直していないので、地図・録画などはそのまま）。
  - `docker-compose.yml` の `container_name` を `test_maehara` にした。イメージ名（`localizer_rl:latest`）・compose のプロジェクト名・
    リポジトリ名（`localizer_rl_docker`）は変えていない。
  - localization_tools（`sync.sh`・`drive/run_test.sh` のコンテナ名など）、CLAUDE.md、Docker の README のコンテナ名を変えた
    （開発ログの過去の記録は当時の名前のまま）。
- 確かめたこと：名前を変えたあとも ROS の設定（Gazebo 用）・地図・録画が残り、`sync.sh push` と録画の一覧が動いた。
- 注意：compose の設定と名前が変わったので、次の `docker compose up -d` でコンテナが作り直される（先に退避する）。

### 32. localization_tools を ros2_ws の下へ移す

- やったこと（ユーザー指示）：コンテナの `/root/localization_tools` を `/root/ros2_ws/localization_tools` へ移した（src の外）。
  リポジトリの直下に `COLCON_IGNORE` を置いた（colcon が中を探さない）。`sync.sh`・`drive/run_test.sh`・`plot/rerender_results.sh`
  の置き場所、Dockerfile の clone 先、README・CLAUDE.md を直した（localization_tools・localizer_rl_docker に commit）。
- 確かめたこと：新しい場所で `sync.sh push`・計算した軌跡の確認・録画の一覧が動き、colcon のパッケージ数は 9 のまま。
  Dockerfile は `docker build --check` で問題なし（再ビルドはしていない。今のコンテナは中で移した）。

### 33. run_test.sh をコンテナの中からも動かせるようにする

- 目的：実機の PC で自己位置推定のコンテナの中から `WHILL=red ./drive/run_test.sh real spin ...` を実行すると、
  `docker: command not found` で止まった（ホストから `docker exec` で動かす作りだったため）。
- やったこと（`localization_tools/drive/run_test.sh`）：
  - docker があればホスト、無ければコンテナの中と判定する。中では `docker exec` を使わずその場で動かし、
    スクリプトのある `localization_tools` を使う（置き場所は `/root/localization_tools` でもよい）。`sync.sh push` もしない。
  - Gazebo のとき、中からは Gazebo を起動し直せないので、`/wheelchair/odom` が来ることだけ確かめる（車椅子は初期位置に置いておく）。
  - 裏で動かす録画・推定は、SIGINT を既定に戻してから起動する（中からでも `pkill -INT` で止まる）。
  - `ros2 topic` は全部 `--no-daemon` にした。確認の途中で、`timeout` の中で最初の `ros2` が CLI のデーモンを起動し、
    デーモンが `timeout` のプロセスグループに入って時間切れのシグナルで壊れた（以後の `ros2 topic` が `!rclpy.ok()` で落ちる）。
- 確かめたこと（Gazebo、`spin`）：3 通りとも最後まで走り、録画・`_info.yaml` ができ、推定のプロセスは残らなかった。
  - ホストから：左 360.3°・右 360.1°・前進 4.31 m。
  - コンテナの中から：左 360.3°・右 360.5°・前進 4.32 m。
  - コンテナの中から実機の流れ（`CONFIG=real_in_gazebo`、走り出しの確認に yes）：実機の上限（0.5 rad/s・0.5 m/s）で
    左 360.0°・右 360.4°・前進 1.47 m。指令を受けるノードと録画するトピックの確認も動いた。
    この録画は Gazebo なので `bags/gazebo/runner_inside_realflow` に移した。
- 実機の PC では、コンテナの中の clone を `git pull` してから、コンテナの中で `WHILL=red ./drive/run_test.sh real spin <bag 名>`。

![Test drive paths of the three checks](dev_log_images/runner_paths.png)

### 34. コンテナ（test_maehara）の中を整理する

- 目的（ユーザー指示）：コンテナの中の重複を消し、仕様の不統一を直す。構成の提案もする。
- 調べたこと：`/root` の下を全部（`ros2_ws` の src・bags・fig・fig_old・map・localization_tools・log、ドットファイル、`/tmp`）。
  同じ中身のファイル（md5）、どこからも使われていない再生の出力、録画の情報ファイルの書き方、ホストとの違い。
  src の 5 つのリポジトリ・localization_tools はホスト・GitHub と同じ中身だった。
- 直したこと：
  - **結果の写し漏れ**：古い置き場所 `bags/gazebo/tune/results*.jsonl` にだけ残っていた 5 行（`results_hv` の hv_avg_* 4 行、
    `results` の final_replay）を `eval/results` に戻した。これで tune の 9 個の jsonl は全部 `eval/results` に含まれる（重複）。
  - **図を全部描き直せるように**：`rerender_results.sh` が results の 73 個のうち約 30 個を作っていなかった。再生の比較 7 組、qr_unstable、
    真値なしの R、取付と倍率、runner_paths を加えた（NDT の R は約 9 分かかるので `FULL=1` のときだけ）。描き直すと
    数値は同じで、json に残る録画のパスだけが今の置き場所（`/root/ros2_ws/bags/gazebo/...`）になった。
  - **録画の情報の書き方**：古い録画の `drive`（`drive_spin.py` など、削除済みのスクリプト）を、今の書き方（localization_tools からの
    パス）にそろえ、削除した commit（b4edf7e）を書いた。予行演習 3 つの用途が名前だけ（「予行演習：rehearsal_clock」）だったので、
    何を確かめたか（Gazebo を止める・推定を止める・Ctrl-C）に直した。メモが消えたログ（`localizer_rl:/tmp/...`）を指していたのも直した。
  - **走行のログを録画の隣に残す**：`run_test.sh` は drive_test.py の出力を `/tmp` にだけ書いていた（コンテナを作り直すと消える）。
    `<bag 名>_drive.log` として録画の隣に写すようにした。残っていた 4 つ（runner_*、rebuild_check_spin）も写した。
    `runner_host_spin` を録り直して確かめた（左 360.2°・右 360.3°・前進 4.32 m）。
  - **一時ファイルが溜まる**：launch がパラメータの一時 yaml を `/tmp` に残し続けていた（launch 1 回で 4〜7 個）。launch ごとの
    ディレクトリに置き、launch が終わるときに消すようにした（localization_bringup 91bde11。合成データのテストで、動いている間はあり、
    終わると消えることを確かめた）。合成データのテストが src の scripts に `__pycache__` を作っていたのも止めた。
  - コンテナの中の localization_tools の git が古い commit を指していた（ファイルは最新）ので、GitHub の最新に合わせた。
- 消すもの（完全な削除なのでユーザーが行う）：重複した `bags/gazebo/tune/*.jsonl`（9 個）、`fig_old`（17 個。16 個は fig に新しい版がある）、
  `/tmp` に残った launch の一時 yaml（23 個）、src の scripts の `__pycache__`。

### 35. 録画・地図・図をホストに置き、確認用の録画を分ける

- 目的（ユーザー指示。34 の提案の 1〜4）：コンテナを作り直しても録画・地図・図が消えないようにする。比較・調整に使う録画と
  ツールの動作確認の録画を分ける。使われていないファイルを消す。git に入っていたバイトコードを外す。
- やったこと：
  - **確認用の録画を `check/` へ**：予行演習 5・run_test.sh の確認 3・作り直しの確認 1 の計 9 個を `bags/gazebo/check/` に移した。
    `run_test.sh` は bag 名を `check/<名前>` にするとそこに録り、`bag_info.py list` は `check/` も表示する（localization_tools a780181）。
  - **データをホストへ**：`/root/ros2_ws/{bags,map,fig}` と `fig_old` を `docker cp` で `localizer_rl_docker/data/` に写した
    （1,572 ファイルの md5 とディレクトリの構成が全部一致）。`docker-compose.yml` で `data/{bags,map,fig}` を割り当て、
    `.gitignore`・`.dockerignore` で git にもビルドの入力にも入れない（ビルドの入力は 161 B）。`docker compose up -d` でコンテナを
    作り直した（ID a5e7c1e23e8a、イメージは同じ）。localization_tools の移動、localization_bringup の反映とビルド、
    履歴・RViz・`known_hosts` の復元をした（localizer_rl_docker 784cb0d）。
  - **バイトコード**：localization_bringup の `launch/__pycache__/*.pyc` を git から外し、`.gitignore` を足した（23767ee。humble には残っている）。
- 確かめたこと：
  - ROS 2 は Gazebo 用のまま。talker・listener のソケットは送信用も含めて全部 `127.0.0.1`（UDP 10160〜10163 と送信用 1 つずつ）、TCP なし、
    有線・無線の LAN で 239.255.0.1 に参加していない。
  - colcon のパッケージは 9 個のまま。合成データのテストが通り、launch の一時 yaml も残らない。
  - Gazebo のテスト走行（`check/volume_check_spin`：左 360.1°・右 360.1°・前進 4.32 m）がホストの `data/bags/gazebo/check/` に録れた
    （ファイルはホストでは root の持ち物）。
- 消すもの（完全な削除なのでユーザーが行う。どれもホストのユーザーの持ち物）：重複した `data/bags/gazebo/tune/*.jsonl`（9 個）、
  `data/fig_old`、使われていない再生の出力 6 個（約 19 MB）。34 で挙げた `/tmp` の一時 yaml と `__pycache__` は作り直しで無くなった。

### 36. テスト走行の動き spin5（5 周の回転）を足す

- 目的（ユーザー指示）：5 周回るテスト走行を用意する（録画はしない）。
- やったこと：`drive/profiles.yaml` に `spin5` を足した。その場で左に 5 周 → 右に 5 周 → 3 秒前進で、速さは `spin` と同じ上限。
  1 周ずつの区間にした（実機の 0.5 rad/s で 5 周を 1 区間にすると約 63 s で、1 区間の上限 60 s を超えて止まる）。
  各方向の最初の周を `left turn`・`right turn` にしたので、`spin` と同じ名前で回転の始まり・反転・前進への切り替えが分かり、
  今の評価・描画（`tune_run.py`・`plot_spin.py` など）がそのまま使える（localization_tools cf719bd）。
- 計算した軌跡（`--simulate`）：Gazebo は計 71 s（1 周 6.8 s）、実機は計 129 s（1 周 12.6 s）、どちらも範囲内（前 4.5 m・1.5 m）。
  区間の変わり目で指令は途切れない。1 周ごとに測るので、終わりの行き過ぎ（1 周あたり 0.1〜0.5° 程度）は 5 周分たまる。

### 37. 実機で WHILL を付けると run_test.sh が動きを読めない不具合を直す

- 目的：実機で `WHILL=red ./drive/run_test.sh real spin5 ...` が `drive_test.py: error: unrecognized arguments: spin5` で止まった。
- 原因と直したこと：
  - `run_test.sh` は `drive_test.py real --whill red spin5` の順に渡す。Python の argparse の `parse_args` は、省略できる位置引数（動き）が
    オプションの後にあると受け取れない。`WHILL` を付けたときだけ起き、これまでの確認では付けていなかったので見逃していた。
    `parse_intermixed_args` にした（`run_test.sh` が使う 7 通りの呼び方で確かめた）。
  - 確かめる途中で、`/ekf_pose` の確認が 10 回に 1 回「トピックの型が分からない」で失敗することが分かった（`--no-daemon` では
    トピックを探す時間が既定 0.5 s）。`run_test.sh` の `ros2 topic` を全部 `--spin-time 3` にした（20 回とも成功）。
- 確かめたこと：実機の流れ（コンテナの中から、`WHILL=red CONFIG=real_in_gazebo`、上限 0.5 rad/s）で Gazebo の車椅子に `spin5` を走らせた
  （`bags/gazebo/check/whill_arg_spin5`）。10 周とも 1 周 360.0〜360.4°（約 13.9 s）、前進 1.49 m で最後まで走った。
- 実機の PC では、push のあとコンテナの中の localization_tools を `git pull` する（`spin5` もそのとき入る）。
- 2026-10-15：別の PC でも同じ修正（91504d8、`parse_intermixed_args`）が push されていたので、マージした（910c56d）。同じ行が重なったが
  コードは同じで、説明の詳しいこちらのコメントを残した。

## 2026-10-15

### 38. robot_localization を廃止し、ファイルを整理する

- 目的（ユーザー指示）：robot_localization（2 段 EKF）に切り替えて比べる機能をやめ、ekf_localizer だけにする。
  比べた結果（23）では、ほとんどの動きで同じ、その場の回転・曲線では ekf_localizer のほうが良かった。
- やったこと（ユーザーの判断：humble にマージ、Docker の名前も変える、過去の robot_localization のデータは消す）：
  - **localization_bringup**：`estimator` 引数、robot_localization の起動、`robot_localization_adapter.py`、`robot_localization.yaml`、
    `gazebo.yaml` の `ekf_filter_node_*`、依存を外し（e22ed8f）、humble に早送りでマージして push した。以後 humble で開発する。
    `robot_localization` ブランチは廃止前の 23767ee のまま残した。オドメトリの共分散・倍率（`odom_covariance`）、
    `joint_state_odometry`、車椅子の色の選択、パラメータの上書きの修正は humble に入った。
  - **localization_tools**（476480a）：`tune_run.py`・`compare_run.py`・`tune_batch.py`・`run_test.sh` から `estimator` を外した。
    評価・描画が robot_localization の adapter から借りていた姿勢の計算を `eval/pose_math.py` に移した。
    合成データのテスト・`replay.sh`・`plot_scale.py`・`qg.json` と、候補の robot_localization の項目（とそれだけのファイル 6 個）、
    結果の robot_localization の行 191 行を消した（git の履歴には残る）。`rerender_results.sh` から robot_localization を含む図を外した
    （`results/` の図は開発ログの記録として残す）。録画するトピックから `/odometry/*` を外した。
  - **Docker**：`ros-humble-robot-localization` を外し、localization_bringup の既定を humble に戻した。GitHub のリポジトリ名を
    `localizer_rl_docker` → `localizer_docker` に変え（古い URL は転送される）、イメージを `localizer_maehara:latest`、
    コンテナを `test`、compose のプロジェクトを `localizer_maehara` にした（86c9ae8）。ホストのディレクトリも `Docker/localizer_docker`。
- 確かめたこと（作り直す前のコンテナで）：ツールの全スクリプトのコンパイル、図の描き直し（43 枚）、新しい呼び方の `tune_run.py` での
  再生（`spin360_w1_ekf2`。跳ねは回転開始 0.79°・反転 1.99°・回転→前進 3.90° で前と同じ程度）、Gazebo のテスト走行
  （`check/norl_check_spin`：左 360.4°・右 360.0°・前進 4.31 m）。
- 作り直し（ユーザーの確認のうえ）：push（localization_bringup の humble、localization_tools の main、Docker）、GitHub の名前の変更のあと、
  イメージ `localizer_maehara:latest` をビルドし（9 パッケージ）、`test_maehara` を外してコンテナ `test`（55e37016c9b9）を作った。
  履歴・RViz・`known_hosts`・`.gitconfig` を戻した。録画・地図・図はホストの `localizer_docker/data` なのでそのまま。
- 作り直したあとに確かめたこと：
  - ROS 2 は Gazebo 用のまま：talker・listener のソケットは送信用も含めて全部 127.0.0.1、TCP なし、LAN で 239.255.0.1 に参加していない。
  - localization_bringup は humble（e22ed8f）、localization_tools は `/root/ros2_ws/localization_tools`（476480a）、robot_localization の
    パッケージは入っていない。colcon のパッケージは 9 個。
  - Gazebo のテスト走行（`check/rebuild_test_spin`：左 360.4°・右 360.1°・前進 4.32 m）が最後まで動き、推定のプロセスは残らなかった。
- 消したもの（ユーザーが実行）：robot_localization の録画 7 個と再生の出力 193 個（約 1.4 GB。bag の中身で robot_localization の出力と
  確かめたものだけを並べたスクリプト）、前のイメージ `localizer_rl:latest`。残りは録画 18 個・再生の出力 246 個（3.6 GB）で、
  robot_localization の出力を含むものは無い。

### 39. 実機の環境を車椅子の色ごとにする（env:=red・blue・white）

- 目的（ユーザー指示）：自己位置推定の起動で、環境（`env:=real`）と車椅子の色（`whill:=<色>`）の 2 つを指定していたのを、
  `env` 1 つにまとめる。`real.yaml` を `red.yaml` にし、`env` の既定を `red` にする。
- やったこと：
  - localization_bringup（bcf0aab）：`param/env/real.yaml` → `red.yaml`（`whill: red`）。色だけが違う `blue.yaml`・`white.yaml` を足した
    （実機の設定を変えるときは 3 つとも直す）。launch の `whill` 引数を外し、色は環境ファイルの `whill` で決める。`env` の既定は `red`。
  - Docker（d3facce）：`localization` コマンドは `WHILL=<色>`（既定 red）を `env:=<色>` にして起動する（今のコンテナにも写した。
    イメージには次のビルドで入る）。
  - テスト走行（localization_tools 05172f5）：`drive/config/real.yaml` の既定の色を blue → red（`WHILL=<色>` は今までどおり）。
- 確かめたこと（コンテナ `test`、`ROS_DOMAIN_ID=99`）：引数は `env`（既定 red）・`use_ekf`・`map_path`・`rviz`。既定・`env:=white`・
  `env:=blue` で起動すると、whill_odometry の入力がそれぞれ `/Drp5_whill_red|white|blue/whill_node/motor_speed_ts` になった。
  `env:=gazebo` も今までどおり起動した。

### 40. 環境ファイルの whill と、odom_covariance の odom_delay を外す

- 目的（ユーザー指示）：実機の環境が車椅子の色ごとのファイル（39）になったので、環境ファイルの `whill` と、`topics` の `{whill}` を
  `Drp5_whill_<色>` に置き換える仕組みは要らない。`odom_covariance` の `odom_delay` は ekf_localizer の `odom_delay` と同じことを
  していた（robot_localization にも効かせるために足したもの）ので外す。
- やったこと：
  - localization_bringup：`red.yaml`・`blue.yaml`・`white.yaml` の `whill` を消し、`topics.motor_speed` を
    `/Drp5_whill_<色>/whill_node/motor_speed_ts` と直接書いた。launch の置き換えを消した。
    `odom_covariance` の `odom_delay`（stamp を戻す処理）を消し、`gazebo.yaml` の遅れの説明は ekf_localizer の `odom_delay` に移した。
    遅れの補正は ekf_localizer の `odom_delay` だけになった（Gazebo・実機とも 0）。
  - localization_tools：過去の候補ファイル 7 個・27 項目の `odom_covariance.odom_delay` を、同じ効果の `ekf_localizer.odom_delay` に書き換えた
    （stamp を戻すのと ekf_localizer が同じだけ戻すのは同じ計算。両方に値があった項目は無い）。
- 確かめたこと：`env:=red`（既定）・`env:=blue` で whill_odometry の入力が `/Drp5_whill_red|blue/...` になり、`odom_covariance` の
  パラメータから `odom_delay` が消えた。Gazebo のテスト走行（`check/nowhill_nodelay_spin`：左 360.5°・右 360.5°・前進 4.32 m）が
  最後まで動き、精度は変更前（`check/rebuild_test_spin`）と同じ程度（yaw の平均 0.18° 対 0.24°、切り替え時の跳ね 2.0° 対 2.5°、z 7 mm）。

### 41. テスト走行の設定も車椅子の色ごとにし、時刻同期と ekf_localizer の README を直す

- 目的（ユーザー指示）：テスト走行の `whill`（`WHILL`・`--whill`・`{whill}`）も外す。実機は時刻同期しているので
  `cloud_stamp_correction: none` が正しい。ekf_localizer の README の値を `ekf.yaml` に合わせる。
- やったこと：
  - localization_tools（2c4d0e2）：`drive/config/real.yaml` を `red.yaml` にし、トピックの `Drp5_whill_<色>` だけが違う `blue.yaml`・
    `white.yaml` を足した。`run_test.sh <gazebo|red|blue|white> <動き> <bag 名>` で、自己位置推定の `env:=<色>` と同じ指定になった。
    録画は今までどおり実機は `bags/real`。情報ファイルの `drive` に target（色）も書く。知らない target は使える名前を表示して止める。
  - localization_bringup（90cc1a7）：環境ファイル・README の「時計は同期していない」を「時刻同期している（`none`）」に直した。
    ノードの図（`docs/node_graph.md`）に、オドメトリが `odom_covariance`（`/localization/odom`）を通ることを描き、実機の図から使っていない
    `cloud_stamp_corrector` を外した（`estimate`・`receipt` のときだけ入る）。
  - ekf_localizer（227b490、ユーザー指示）：README の `predict_rate` 20.0・`gate_ndt` 1.0e5・`gate_odom` 1.0e5・`odom_delay` 0.0 を
    `ekf.yaml` に合わせ、コードの既定も書き添えた。
- 確かめたこと：Gazebo（`run_test.sh gazebo spin check/color_target_gazebo`：左 360.3°・右 360.4°・前進 4.32 m）と、実機の流れを
  Gazebo で（コンテナの中から `CONFIG=real_in_gazebo run_test.sh red spin`、上限 0.5 rad/s：左 360.4°・右 360.2°・前進 1.46 m）が最後まで動いた。
  `drive_test.py` は red・blue・white で `/Drp5_whill_<色>/whill_node/cmd_vel` を使う。
- `estimate` の動き（`cloud_stamp_corrector`）：点群ごとに d = 受信時刻 − stamp（時計のずれ + 通信の遅れ）を計り、直近 10 s の
  d の最小値を「時計のずれ + 最小の遅れ」とみなして、stamp + その値（受信時刻を超えない）を点群の時刻にする。d が今の最小値より
  0.5 s 以上大きい状態が 5 回続くと、相手の時計が戻ったとみなして推定し直す。

### 42. 点群の時刻の estimate と、whill_odometry の時刻 0 の代わりの処理を廃止する

- 目的（ユーザー指示）：実機は時刻同期しているので、時計のずれを推定して直す `estimate` は要らない。`motor_speed_ts` の時刻が
  0 になることが無くなったので、whill_odometry の「時刻 0 のときは受信時刻で代える」処理も要らない。
  （`estimate` は時刻同期していても、点群の時刻を最小の通信の遅れの分だけ遅らせる。名前を `auto` にする案は、
  「必要なときだけ直す」と読めて誤解を招くので採らなかった。点群の時刻の設定はオドメトリには効かない）
- やったこと（lidar_localization・whill_odometry を workspace に clone した）：
  - lidar_localization（70414e4）：`cloud_stamp_corrector` を、受信した時刻（− `min_transport_delay`）にするだけのノードにした。
    `mode`・`window`・`jump_threshold`・`jump_count` を外した。
  - localization_bringup（04438c9）：`cloud_stamp_correction` は `none`・`receipt` だけ。`receipt` のときだけ `cloud_stamp_corrector` を起動し、
    `estimate` などほかの値は分かるエラーで止める。
  - whill_odometry（2c6b34e）：`use_stamped_input: true` なら入力の stamp をそのまま使う（0 のときの代わりの処理を外した）。
- 確かめたこと（コンテナ `test`、`ROS_DOMAIN_ID=99`）：3 パッケージをビルドした。`cloud_stamp_corrector` は入力の時刻（1000 s）に関係なく
  受信した時刻を付けた。whill_odometry は時刻 0 の入力の出力も 0（受信時刻にしない）、2003 s の入力は 2003 s、v は 1.0 m/s で正しい。
  環境ファイルを `estimate` にすると「none・receipt だけ」と出て止まり、`receipt` なら `cloud_stamp_corrector` が起動した。

### 43. 点群とオドメトリの時刻を clock_synced（true / false / auto）でそろえて決める

- 目的（ユーザー指示）：時刻の扱いを `clock_synced` 1 つにし、NDT（点群）とオドメトリでそろえる。`true` は stamp をそのまま、
  `false` は受信した時刻、`auto` は PC の時刻と 0.1 s 以上ずれていたら受信した時刻・ずれていなければ stamp。
- やったこと：
  - localization_bringup（63789e6）：環境ファイルの `cloud_stamp_correction` を `clock_synced` に置き換えた（残っていれば分かるエラー）。
    実機（red・blue・white）・Gazebo とも `true`。しきい値は `clock_offset_threshold`（既定 0.1 s）。`odom_covariance` に `stamp_mode`
    （stamp / receipt / auto）を足した（Gazebo・実機のどちらのオドメトリもここを通る）。
  - lidar_localization（eba69f6）：`cloud_stamp_corrector` に `mode`（receipt / auto）と `auto_threshold` を足した。`auto` は受信した時刻を
    使った数とずれの最大を 10 s ごとにログに出す。
  - sim time で `/clock` を受け取る前（今の時刻が 0）は、どちらも stamp のまま渡す。最初の版では Gazebo の起動直後の約 1 s、
    オドメトリ 49 回の時刻を 0 にしていた（ずれ 7040 ms と出た）ので直した。
- 確かめたこと（コンテナ `test`）：
  - 作ったメッセージ（受信の 0.02 s 前・0.5 s 前・0.3 s 後・1000 s）で、`receipt` は全部受信した時刻、`auto` は 0.02 s 前だけ stamp のまま、
    `stamp` は全部そのまま（点群・オドメトリとも同じ）。
  - launch：`true` → `cloud_stamp_corrector` なし・`stamp_mode: stamp`、`false` → receipt・receipt、`auto` → auto・auto。
  - Gazebo を `auto` で 1 周ずつ走らせると、受信した時刻 − stamp は点群 −4〜+7 ms（230 回）、オドメトリ 0 ms（1487 回）で、
    受信した時刻に切り替わったのは 0 回。既定（`true`）のテスト走行（`check/clock_synced_true`）も最後まで動き、精度は同じ程度
    （yaw の平均 0.21°、切り替え時の跳ね 2.3°）。
- 注意：実機の点群は、ラズパイで 1 回転分（20 Hz で 50 ms）をまとめてから LAN で送る。stamp が 1 回転の始めの時刻なら、時刻同期していても
  受信した時刻 − stamp は 50 ms + 転送の時間になり、0.1 s に近づくかもしれない（未測定）。`auto` を使う前に、ログの
  「receipt time used for …」で確かめる。

### 44. オドメトリのパラメータの置き場所をほかとそろえる

- 目的（ユーザー指示）：whill_odometry の設定だけ `config/`（NDT・EKF は `param/`）で、`odom_covariance` の値だけ
  localization_bringup の `param/odom_covariance.yaml` にあった。ほかと同じ置き方にする。
- やったこと：
  - whill_odometry（`config/odometry.yaml` → `param/odometry.yaml`）。launch と `odom_params` コマンド（Docker）も合わせた。
  - localization_bringup：`param/odom_covariance.yaml` をやめ、`R_odom`・`odom_noise_alpha`・`R_odom_other`・`accel_noise_tau`・`odom_scale` を
    `gazebo.yaml`・`red.yaml`・`blue.yaml`・`white.yaml` の `parameters.odom_covariance` に書いた（値は同じ。Gazebo の倍率だけ [1, 0.922]）。
    時刻の `stamp_mode`・`auto_threshold` は launch が `clock_synced` から入れる。
- 確かめたこと：`env:=red` で odom_covariance の `R_odom` [0.0025, 0.005]・`odom_scale` [1, 1]、whill_odometry の `tread_width` 0.495・
  `use_stamped_input` true、`env:=gazebo` で `odom_scale` [1, 0.922]。whill_odometry 単体の launch も新しい場所を読んだ。
  Gazebo のテスト走行（`check/odom_params_env`）が最後まで動いた（yaw の平均 0.27°、切り替え時の跳ね 2.7°。同じ値の前 3 回は 0.18〜0.24°・
  2.0〜2.5° で、走行ごとのばらつきの範囲）。

### 45. localization_tools のコマンドを足す

- 目的（ユーザー指示）：テスト走行・録画の一覧を、`localization` などと同じくコマンドで呼べるようにする。
- やったこと（localizer_docker の `src/aliases.txt`）：`test_drive`（`drive/run_test.sh`）、`test_list`（動きの一覧。
  `test_list red spin5` で走る前の計画）、`bags`（録画の一覧。`bags --source real` で実機だけ）。
  名前に空白は使えず、`test` はシェルの組み込み（`test -d` など）なので `_` を付けた。今のコンテナにも写した（イメージには次のビルドで入る）。
- 確かめたこと：コンテナ `test` で 3 つとも動き、組み込みの `test` もそのまま使える。
- 2026-10-15：ユーザー指示で `bags` を `bags_list` にし、`bags_list real`・`bags_list gazebo` で絞れるようにした。
- 2026-10-15：ユーザー指示で `localization` コマンドを `localization [red|blue|white|gazebo]`（既定 red）にした（環境変数 `WHILL` をやめた）。
  無い名前は使える環境を表示して止める。`scanmatch_cli <地図> white` で white.yaml・地図が渡ることを確かめた。
- 2026-10-15：ユーザー指示で `localization white SC10_4_0.05` のように地図も渡せるようにした（選ぶ画面を出さない。名前なら `/root/ros2_ws/map/` の中、
  `.pcd` は省ける、パスでもよい。無い地図は地図の一覧を表示して止める）。`white.yaml` と地図が launch に渡ることを確かめた。
- 2026-10-15：ユーザー指示で Docker の README（コマンドの一覧など）をコンテナの `/root/README.md` にも入れた（Dockerfile の COPY。今のコンテナにも写した）。
- 2026-10-15：ユーザー指示で、その README の置き場所を `/root/ros2_ws/README.md` に変えた。
- 2026-10-15：ユーザー指示で `test_drive`・`test_list` を `drive`・`drive_list` にし、bag 名を省くと `<target>_<動き>_<年月日_時分秒>` を付けるようにした
  （`run_test.sh` 自体で。始めに `== bag: <名前>` と表示する）。

### 46. パラメータ推定用の動きと、R_odom を直進と車輪の間隔から求める

- 目的（ユーザー指示）：
  - R_odom の v は定速の直進から求め、omega は v の R と車輪の間隔から計算する。
  - 観測ノイズの推定で、残差のヒストグラムと正規分布の図を出す。
  - パラメータ推定専用の動きを作り、推定とセットで回す。速度・角速度・秒数・回転数は param ファイルで設定する。
- やったこと（localization_tools）：
  - `noise/estimate_noise.py`：
    - R_v は直進の区間の v の残差（x 積分相関時間）から求める。
    - R_omega = 4 R_v (s_omega/s_v)² / b²（左右の車輪のノイズが独立で同じ大きさと仮定。b は `--tread`、s は今の倍率）。
    - 直接測った omega の残差も並べる。
  - ヒストグラム `_hist.png`（`plot_noise.plot_hist`）：
    - 残差（確率密度）に、残差の σ（R に使う値）と頑健な σ（1.4826 x 中央絶対偏差）の正規分布を重ねる。尖度と ±4.5 σ の外の点の数も書く。
    - `ndt_init_noise.py` も同じ図を出す。`--from-json` で、計算し直さずに図だけ描ける。
  - 動き `calib`（`drive/profiles.yaml` の `generate: calib`）：値は `param/calib.yaml` の `motion`（Gazebo・実機で共通の 1 組。ユーザー指示）。
    - 順番：止まる 5 s → その場で左右に 2 周ずつ（0.4 rad/s）→ 0.4 m/s x 15 s の直進を 2 往復（折り返しは 180°）。
    - 上限を超える値なら走らない。
  - `calib/run_calib.sh <target>`（コマンド `calib`）：走って録画し、続けて `calib/estimate_all.py`（コマンド `calib_estimate`）で推定する。
    - トピック・フレーム・倍率・車輪の間隔は target の設定から読む。車輪の間隔は Gazebo 0.492（`drive/config/gazebo.yaml` の `tread`）、
      実機は whill_odometry の `tread_width`。
    - 結果は `fig/calib/<bag>/summary.yaml`（env には書き込まない。ユーザー指示）。
  - 直した不具合：`estimate_calibration.py` の omega の倍率は、左右の旋回の yaw の変化を符号付きで足していた
    （左右の周回数が同じだと打ち消し合って 0.14 になった）ので、絶対値で足す。前の結果（16）は 0.9244 → 0.9240。
    同じ stamp の NDT があると並べ替えで落ちていたのも直した。
  - ホストの NVIDIA ドライバの更新（libnvidia-egl-wayland 1.1.17 → 1.1.21）でコンテナが起動しなくなった。
    ユーザーが `/usr/lib/x86_64-linux-gnu/libnvidia-egl-wayland.so.1.1.17` → `1.1.21` のリンクを作り、作り直さずに起動できた。
- 結果（Gazebo `gazebo_calib_test`、252 s、真値と比べる）：
  - 倍率：omega 0.9182（区間ごとに 0.913〜0.924、真値 0.913〜0.924 と一致。**左回り 0.921〜0.924・右回り 0.913〜0.914 と向きで違う**）、
    v 1.0004（真値 0.9999）。
  - 取付：x −170.6 mm・y −2.4 mm（URDF −170・0。円の当てはめの rms 1.9 mm）、yaw −0.03°、roll −0.03°・pitch 0.00°。
  - R_odom：σ_v 0.00011 m/s → R_v 1.1e-8、そこから R_omega 1.6e-7（σ 0.0004 rad/s）。直接測った omega の σ は
    直進中 0.00018・旋回中 0.0031 rad/s（R_omega の 8 倍）。
    - Gazebo のオドメトリは直進中ほとんどばらつかない。今の `gazebo.yaml` の R_odom [2.5e-3, 5e-3] より 5 桁小さい。
    - 旋回中のばらつきは車輪の速度のノイズからは説明できない（滑りなど）。
    - 2026-10-12 の spin360_w1_ekf2（1 rad/s）でも、計算した R_omega の σ 0.00039 に対し、旋回中 0.011 rad/s。
  - NDT の残差（動いている区間）：σ x 0.9・y 0.7・z 1.5 mm、roll 0.019・pitch 0.021・yaw 0.029°。
    - spin360（1 rad/s）の y 6.2 mm・yaw 0.23° より小さい（0.4 rad/s で遅いため）。
    - 裾が重く（尖度 5〜410）、頑健な σ は残差の σ の 0.2〜0.6 倍。
  - `ndt_init_stops`（15）のヒストグラム：初期値にノイズを足した NDT の y は ±40 mm に別の山がある（近くの別の解）。
  - **`gazebo.yaml` の R・倍率は変えていない**（入れるかはユーザーの判断。13・15 では、R を小さくすると再生で悪化した）。

![パラメータ推定用の動きでの残差のヒストグラムと正規分布](dev_log_images/calib_gazebo/noise_hist.png)
![取付と倍率](dev_log_images/calib_gazebo/mount_scale.png)
![NDT の R（真値 + ノイズの初期値）の誤差のヒストグラム](dev_log_images/ndt_init_stops_hist.png)
- 2026-10-15：ユーザー指示で直進を片道だけにした。
  - `param/calib.yaml` の `motion` は `stop_time`・`spin_omega`・`spin_turns`・`straight_v`・`straight_time` の 5 つ。
  - 直進は 0.4 m/s x 20 s = 8 m。往復をやめた分、15 s から延ばした。
  - Gazebo（`gazebo_calib_oneway`）：走行 98 s、run_calib.sh 全体で 2 分 48 秒（Gazebo の起動し直しと推定器の起動待ちを含む）。
  - 推定だけなら 8 s（252 s の録画）。走行時間ほどはかからない。
  - 結果は往復のときとほぼ同じ：
    - 倍率 omega 0.9193・v 1.0006。取付 x −170.5・y −2.1 mm、yaw −0.01°。
    - R_v 9.9e-9、R_omega 1.4e-7（直接測った omega の σ：直進 0.00018・旋回 0.0032 rad/s）。
    - roll・pitch は −0.14°・+0.06° で、往復のときの −0.03°・0.00° と違う。止まる場所が 2 か所だけで、その場所の床の傾きに左右される。参考値。

### 47. パラメータ推定を calibration/ にまとめ、NDT の R は止まる区間だけ流す

- 目的（ユーザー指示）：
  - 推定のファイルを drive と分け、`calibration/` にプログラムとパラメータを置く。推定の動きは 1 つで、推定専用のパラメータにする。
  - NDT の R（`ndt_init_noise.py`、約 9 分）は、止まっている区間だけを時間で区切って流す。安定してから 10 s ほどを使う。再生は速くしない。
  - 初期値のノイズは正規分布で、σ は 6 軸それぞれ 1 つ。パラメータで設定する。
- やったこと（localization_tools）：
  - `noise/`・`calib/`・`param/` を `calibration/` にまとめた。
  - 設定は `calibration/param/motion.yaml`（動き 6 つ）と `estimation.yaml`（推定）。
    - `estimation.yaml` は各プログラムのオプションの既定値で、`params.py` が読む。中身は区間の取り方・窓・Gazebo の車輪の間隔・ndt_init の
      `settle` 1 s・`use_time` 10 s・`lead` 1 s・`passes` 3・`sigma`。
    - `drive/config/gazebo.yaml` の `tread` は `estimation.yaml` に移した。
  - 動きは `calibration/motion.py` が作り、`drive/run_test.sh` に `PROFILES`（新しい環境変数）で渡す。drive の `profiles.yaml` からは外した。
    - 止まる時間を 12 s に延ばした。
    - 出発地点で 4 方向（90° ずつ）に止まる段を足した（`stop_headings`）。NDT の R に、いろいろな向きの止まる区間が要るため。
    - 順番：4 方向に止まる → 左右に 2 周ずつ → 止まる → 片道 8 m → 止まる。実機の上限で 171 s、Gazebo 177 s。計画はコマンド `calib_plan`。
  - `ndt_init_noise.py`：区間ごとに `ros2 bag play --start-offset` で、使う区間の 1 s 前から流す。区間の終わりの点群が届いたら止める。
    - Humble の `ros2 bag play` には終わりの時刻の指定が無いため、こうした。
  - `estimate_all.py`（Gazebo）は `ndt_init_noise.py` も行う。`--no-ndt-init` で省ける。
  - コマンド：`calib_params` は 2 つの設定を開く。`calib_plan <target>` を足した。
- 結果：
  - `stops_ekf`（13 か所 x 5 s。使えるのは各 4 s）の ndt_init は約 9 分 → 5 分 20 秒。σ はほぼ同じ
    （x・y・z 13.6・27.7・20.4 mm、roll・pitch・yaw 0.19・0.19・0.74°。全体を流したときは 13.6・27.9・20.6 mm、0.20・0.18・0.74°）。
  - Gazebo `gazebo_calib`（新しい動き）：
    - 推定は 309 s（ndt_init が 6 区間 x 10 s x 4 回、各回 609 スキャン）。
    - 倍率 omega 0.9196・v 1.0012。取付 x −171.2・y −2.0 mm、yaw −0.03°。R_v 1.2e-8 → R_omega 1.7e-7。
    - ndt_init の R_ndt の σ：x・y・z 13.6・27.5・24.4 mm、roll・pitch・yaw 0.21・0.23・0.72°（`stops_ekf` とほぼ同じ）。
      y の ±40 mm の別の山（近くの別の解）も同じように出た。

![新しい動きでの NDT の R（真値 + ノイズの初期値）の誤差のヒストグラム](dev_log_images/calib_gazebo2/ndt_noise_hist.png)
![新しい動きでの残差のヒストグラム](dev_log_images/calib_gazebo2/noise_hist.png)
- 2026-10-15：ユーザー指示で、名前を calibration を基準にした。プログラム・変数・コマンドに estimate を入れない。
  - プログラム：
    - `estimate_all.py` → `calibrate.py`
    - `estimate_noise.py` → `calibrate_noise.py`
    - `ndt_init_noise.py` → `calibrate_ndt_noise.py`
    - `estimate_calibration.py` → `calibrate_mount_scale.py`（図は `plot_mount_scale.py`）
    - `run_calib.sh` → `run_calibration.sh`
  - 設定：`param/estimation.yaml` → `param/calibrate.yaml`（`ndt_init` の節 → `ndt_noise`）。
  - コマンド：
    - `calib` → `calibration`、`calib_estimate` → `calibrate`
    - `calib_plan` → `calibration_plan`、`calib_params` → `calibration_params`
  - 動き・出力：
    - 動きの名前と bag 名：`calibration`（`<target>_calibration_<日時>`）。
    - 結果：`fig/calibration/<bag>/` の `noise.*`・`mount_scale.*`・`ndt_noise.*`・`summary.yaml`（summary の取付は `calibrated`）。
  - 変数：`est`・`cal`・`est_odom` などを `settings`・`mount_scale`・`var_odom` などにした。
  - そのままにしたもの：前の録画（`gazebo_calib_test`・`gazebo_calib`）と開発ログの図の名前（`results/calib*.png`・`ndt_init_stops*`）。
    `results/calib_gazebo*/` の中は新しい出力の名前（`mount_scale.png`・`ndt_noise*.png`）にそろえた。
  - 確かめたこと：
    - コマンド `calibration_plan gazebo`、動きのファイルの受け渡し。
    - `calibrate gazebo gazebo_calib`（309 s。結果は前と同じ）。
    - `rerender_results.sh` のパラメータ推定の部分。

### 48. 推定用の動きを簡単にし、取付の yaw をオドメトリの平均で求める

- 目的（ユーザー指示）：
  - 動き：出発地点の 4 方向で止まる段は要らない（その場で 12 s 止まればよい）。旋回は左右 2 周ずつではなく、片方に 4 周。
  - 取付の yaw：少しまっすぐ進まないことを考える。オドメトリは振動するので、速度が安定してからの区間全体で v・omega を 1 つずつ求めて使う。
  - ヒストグラム：縦軸は全体を 1 とした棒ごとの割合にし、NDT の x, y, z と roll, pitch, yaw で縦軸をそろえる。
- やったこと：
  - 動き（`motion.yaml` は 5 つ）：止まる 12 s → その場で左に 4 周（0.4 rad/s）→ 止まる → 直進 0.4 m/s x 20 s → 止まる。
    実機の上限で 119 s。
  - `calibrate_mount_scale.py` の取付の yaw：
    - 直進の区間で、オドメトリの v が区間の後半の平均の 5 % 以内に入ってから（`calibrate.yaml` の `mount_scale.steady_tol`）、
      平均の v・omega（omega は推定した倍率を掛ける）を求める。
    - その一定の v・omega で動く円弧を、車体の位置に最小二乗で当てはめて、進む向きを出す。円弧の始点・向きと長さの倍率は線形で解ける。
    - 車体の位置は LiDAR の位置 − R(yaw_L) m'（m' は旋回で求めた取付。取付の yaw に左右されない）。
    - 取付の yaw は、LiDAR の yaw − 進む向きの平均。
    - 前の求め方（始点と終点を結ぶ向き）は比べるために出す。
  - `plot_hist`：
    - 縦軸は「その棒に入るサンプルの数 / 全体の数」（±4.5 σ を 45 本）。正規分布は棒の幅を掛けた割合。
    - NDT の 6 つの図は、縦軸の範囲を 6 つの中の最大にそろえる。
- 結果（Gazebo `gazebo_calibration`。走行と推定で 344 s。NDT の R は 3 区間 x 10 s x 4 回で、各回 307 スキャン）：
  - 倍率：omega 0.9230（左回りだけ）・v 1.0007。
  - 取付：x −171.6 mm、y −1.0 mm、yaw −0.010°（始点と終点を結ぶ向きでは −0.013°）。
    roll −0.12°・pitch 0.03° は、止まる場所が 2 か所だけなので参考値。
  - 前の録画で、取付の yaw を 2 つの求め方で比べた（直進中の NDT の yaw の変化 0.01〜0.19°）：
    - `gazebo_calib`：−0.020° と −0.026°。
    - `gazebo_calib_test`（4 区間）：−0.117・−0.016・−0.008・+0.019° と −0.102・−0.014・−0.003・+0.017°。
    - 真値は 0°。Gazebo はほぼまっすぐ進むので、差は 0.015° 以内だった。
  - R：R_v 1.2e-8 → R_omega 1.65e-7。NDT の R（真値 + ノイズ）の σ：x・y・z 13.2・27.1・25.6 mm、roll・pitch・yaw 0.19・0.25・0.70°
    （前の 6 区間とほぼ同じ）。

![簡単にした動きでの残差のヒストグラム（縦軸は割合）](dev_log_images/calibration_gazebo/noise_hist.png)
![NDT の R（真値 + ノイズの初期値）の誤差のヒストグラム（6 つの縦軸をそろえた）](dev_log_images/calibration_gazebo/ndt_noise_hist.png)

### 49. R_ndt を走行中の残差だけで求め、取付の yaw を各時刻で求める（Gazebo で LiDAR を 5° 回して試験）

- 目的（ユーザー指示）：
  - ヒストグラム：正規分布は外れ値に左右されない σ の線だけを青で描く。棒は黒で縁取る。縦軸のラベルは Relative frequency。
  - NDT の R は、走行中の NDT の位置が滑らかな動きからどれだけばらつくか、で求める（「真値 + ノイズ」の初期値の方法をやめる）。最初の停止もやめる。
  - 取付の yaw：NDT とオドメトリを平滑化して各時刻で求め、外れ値を除いて平均する。Gazebo で LiDAR をわざと 5° ずらして試す。
- やったこと：
  - `plot_hist`：正規分布は頑健な σ（1.4826 x 中央絶対偏差）の青の線 1 本。棒は黒で縁取る。縦軸は Relative frequency。
    残差の σ（R に使う値）と、v と車輪の間隔からの omega の σ は図の上の文字（2 行）にした。
  - `calibrate.py` から `calibrate_ndt_noise.py`（真値 + ノイズ）を外した（単独では使える）。R_ndt は `calibrate_noise.py` の走行中の残差
    （前後 0.5 s の局所 1 次式からのばらつき x 積分相関時間）。
  - 動き：その場で左に 4 周 → 止まる 5 s → 直進 0.4 m/s x 20 s → 止まる 5 s（実機の上限で 93 s）。
    最初の停止をやめ、止まる時間を 12 s から 5 s にした（12 s は真値 + ノイズの方法で 10 s 使うためだった）。
  - `calibrate_mount_scale.py`：取付の yaw の `pointwise`（既定）を足した。
    - オドメトリの v が安定してからの直進の区間で、車体の位置（LiDAR の位置 − 取付）と LiDAR の yaw を前後 0.5 s の局所 1 次式で平滑化する。
    - 各時刻の「LiDAR の yaw − 進む向き（位置の傾き）」を求める。オドメトリ（同じ窓で平滑化）の v が安定していない時刻は使わない。
    - 中央値から 3 x 1.4826 MAD より離れた値を除いて平均する。
    - 円弧の当てはめ（`arc`）と、始点と終点を結ぶ向き（`chord`）も並べて出す。図の右端に各時刻の値と外れ値を描く。
  - Gazebo（ユーザー指示。`gazebo_changes.md` の 3）：`wheelchair_2.xacro` の LiDAR の取付を、Gazebo に渡すモデルだけ yaw +5° にした。
    推定器が使う TF は 0° のままで、実機で取付がずれているのと同じ状態。試験のあと元に戻し、Gazebo を起動し直した。
    - 初めに試したセンサの `<pose>` の変更は効かなかった。Gazebo が固定の関節でつながったリンクを 1 つにまとめるとき、センサの pose を上書きするため。
- 結果：
  - LiDAR を 5° 回した Gazebo（`gazebo_calibration_yaw5`。走行 + 推定 161 s）での取付：
    - yaw：pointwise +5.002°（各時刻の sd 0.21°、187 点、外れ値 1）、arc +4.985°、chord +5.013°（真値 5.000°）。
    - x −170.5・y −1.9 mm（真値 −170・0）。
    - 取付が TF とずれていても NDT と推定器は動いた。ただし走行中の NDT の残差の σ は少し大きくなった
      （x 1.4・y 2.0 mm、ずらしていないとき 0.8・0.7 mm）。
  - ずらしていない録画での yaw（真値 0°）：

    | 録画 | pointwise | arc | chord |
    |---|---|---|---|
    | `gazebo_calibration` | −0.005° | −0.010° | −0.013° |
    | `gazebo_calib` | −0.016° | −0.020° | −0.026° |
    | `gazebo_calib_test`（4 区間） | −0.071〜+0.004° | −0.117〜+0.019° | −0.102〜+0.017° |

  - 各時刻の値は ±0.3° ほどゆっくり揺れ、外れ値はまとまって出る（1 点ずつ独立ではない）。そのため、各時刻の sd から平均のばらつきを出すと小さく見積もりすぎる。

![LiDAR を 5° 回した Gazebo での取付と倍率（右端が各時刻の取付の yaw）](dev_log_images/calibration_gazebo_yaw5/mount_scale.png)
![同じ走行の残差のヒストグラム（頑健な σ の正規分布、縦軸は相対度数）](dev_log_images/calibration_gazebo_yaw5/noise_hist.png)

### 50. 取付と倍率を IEEE T-RO の方法（Censi ほか 2013）で検証し、yaw の図を足す

- 目的（ユーザー指示）：
  - 49 で挙げた IEEE Transactions on Robotics の方法で検証する。
  - 取付の yaw の時間推移と最終値の図を足す。
  - 図の枠を 4 辺とも黒にする（MATLAB の box on）。49 では棒の縁を黒にしていたが、指示は図の枠だった。
- 論文：A. Censi, A. Franchi, L. Marchionni, G. Oriolo, "Simultaneous Calibration of Odometry and Sensor Parameters for Mobile Robots,"
  IEEE Transactions on Robotics, vol. 29, no. 2, pp. 475–492, 2013（DOI 10.1109/TRO.2012.2226380）。
  - 実在を確かめた（Caltech・Sapienza の機関リポジトリ、IEEE Xplore）。
  - 本文は公開されていなかったので、式は著者の公開実装（github.com/AndreaCensi/calibration の `solver2_meat.cpp`・`calib_tuple.cpp`）で確かめた。
- やったこと：
  - `calibration/calibrate_joint.py`：
    - 区間（1 s）ごとに、左右の車輪の速度とセンサの動きを組にする。
      車輪の速度はオドメトリから戻した v ± omega b0/2、センサの動きは NDT の LiDAR の姿勢の差。
    - 1 段目：s_th = T (J21 u_L + J22 u_R) を線形の最小二乗で解く。
    - 2 段目：l ⊕ s = o ⊕ l から M = Σ L_kᵀ L_k を作り、x = [b, l_x, l_y, cos, sin] を cos² + sin² = 1 の制約付きで最小にする
      （b, l_x, l_y を消去した 2 x 2 の最小固有値。著者の実装のラグランジュ乗数の解と同じ）。
    - 残差の上位 1 % を除いて解き直す（4 回。著者の実装の既定）。ばらつきはブートストラップ 200 回。
    - 設定は `calibrate.yaml` の `joint`。`calibrate.py` が比べるために行い、`summary.yaml` の `joint_censi2013` に出す。
  - `calibrate_mount_scale.py`：取付と倍率の図（`mount_scale.png`）の右端の yaw は外し、別の図 `mount_scale_yaw.png` にした
    （各時刻の値・外れ値・最終値と、pointwise・arc・chord の値）。
  - 図の枠（`box_on`）：パラメータ推定の図はすべて 4 辺とも黒にした。ヒストグラムの棒の黒い縁はやめた。
- 結果（Gazebo。Censi の方法と今の方法の比較）：

  | 録画 | 方法 | omega の倍率 | v の倍率 | 取付 x [mm] | 取付 y [mm] | 取付 yaw [°] |
  |---|---|---|---|---|---|---|
  | `gazebo_calibration_yaw5`（真値 yaw 5°） | Censi | 0.9211 | 1.0009 | −170.6 ± 0.5 | −2.4 ± 0.8 | **+5.012 ± 0.071** |
  | | 今の方法 | 0.9212 | 1.0010 | −170.5 | −1.9 | **+5.002**（pointwise） |
  | `gazebo_calibration` | Censi | 0.9228 | 1.0008 | −171.4 | −1.6 | −0.011 ± 0.013 |
  | | 今の方法 | 0.9230 | 1.0007 | −171.6 | −1.0 | −0.005 |
  | `gazebo_calib` | Censi | 0.9197 | 1.0013 | −171.0 | −2.7 | −0.029 ± 0.038 |
  | | 今の方法 | 0.9196 | 1.0012 | −171.2 | −2.1 | −0.016 |
  | `gazebo_calib_test` | Censi | 0.9175 | 1.0010 | −171.3 | −3.9 | −0.026 ± 0.017 |
  | | 今の方法 | 0.9182 | 1.0004 | −170.6 | −2.4 | −0.020 |
  | `spin360_w1_ekf` + `ekf2` | Censi | 0.9236 | 0.9996 | −170.8 | −3.9 | +0.027 ± 0.005 |
  | | 今の方法 | 0.9233 | 0.9995 | −171.3 | −3.7 | +0.022 |

  - 2 つの方法の差は、倍率 0.002 以内、x・y 1.5 mm 以内、yaw 0.02° 以内だった。
  - Censi の方法の車輪の間隔 b は 0.533〜0.537 m（設定 0.492 m。回転中の滑りで実効的に広い。前に求めた 0.532〜0.535 m と同じ）。
    左右の車輪の倍率はほぼ同じ（差 0.0002 以内）。
  - Censi の方法は旋回と直進の全部の区間を 1 つの最小二乗で使い、ブートストラップでばらつき（yaw ± 0.01〜0.07°）も出る。

![LiDAR を 5° 回した Gazebo での取付の yaw（各時刻と最終値）](dev_log_images/calibration_gazebo_yaw5/mount_scale_yaw.png)
![同じ走行の取付と倍率（枠は 4 辺とも黒）](dev_log_images/calibration_gazebo_yaw5/mount_scale.png)

### 51. 取付の yaw を最小二乗の円弧の当てはめに決める

- 目的（ユーザー指示）：取付の yaw は元の方法のうち最小二乗を使うもの（円弧の当てはめ）に決め、論文の方法（Censi ほか 2013）は消す。
- やったこと：
  - `calibrate_mount_scale.py`：取付の yaw は円弧の当てはめだけにした。
    - オドメトリの v が安定してからの平均の v・omega で動く円弧を、車体の位置に最小二乗で当てはめる。
    - 各時刻の「LiDAR の yaw − 進む向き」を平均する。
    - 各時刻の方法（pointwise）と、始点と終点を結ぶ方法（chord）は消した（`calibrate.yaml` の `yaw_method`・`yaw_window`・`yaw_outlier_k` も）。
  - `calibrate_joint.py`（Censi ほか 2013）を消し、`calibrate.py` と `calibrate.yaml` の `joint` からも外した。比べた結果は 50 に残す。
  - `mount_scale_yaw.png`：各時刻の「LiDAR の yaw − 当てはめた円弧の進む向き」と最終値（平均）、今の設定（TF）。
- 結果（Gazebo）：
  - LiDAR を 5° 回した録画：+4.985°（各時刻のばらつきの sd 0.026°）。
  - ずらしていない録画：−0.010°（sd 0.026°）。

![取付の yaw（円弧の当てはめ。各時刻と最終値）](dev_log_images/calibration_gazebo_yaw5/mount_scale_yaw.png)

### 52. 取付の yaw を各時刻で求め、外れ値を RANSAC で除く

- 目的（ユーザー指示）：51 で決めたのは円弧の当てはめではなく、各時刻の方法（NDT とオドメトリを平滑化して各時刻で取付の yaw を出し、外れ値を除いて平均）だった。
  外れ値の除き方を RANSAC にする。
- やったこと（`calibrate_mount_scale.py`）：
  - 各時刻の値の出し方は 49 と同じ：車体の位置と LiDAR の yaw を前後 0.5 s で平滑化し、オドメトリの v が安定していない時刻は使わない。
  - RANSAC：
    - 各時刻の値を 1 つ選んで仮の値とし、0.3°（`ransac_threshold_deg`）以内のインライアを数える。200 回（`ransac_iterations`。乱数の種は固定）。
    - インライアが最も多いものを選び、その平均のまわりでインライアを選び直して平均（定数の最小二乗）する。
  - 円弧の当てはめは消した。
  - `mount_scale_yaw.png` は、インライア（緑）・外れ値（橙）・最終値（青）。
- 結果（Gazebo。閾値ごとの取付の yaw）：

  | 録画（真値） | 0.2° | 0.3°（既定） | 0.5° |
  |---|---|---|---|
  | `gazebo_calibration_yaw5`（5°） | +5.035°（外れ値 63 / 188） | +5.005°（26 / 188） | +5.002°（3 / 188） |
  | `gazebo_calibration`（0°） | −0.005° | −0.005° | −0.005° |
  | `gazebo_calib`（0°） | −0.011° | −0.033° | −0.019° |
  | `gazebo_calib_test`（0°、4 区間の平均） | −0.011° | −0.014° | −0.019° |

  - どの閾値でも真値との差は 0.04° 以内。0.2° では 5° の録画（取付が TF とずれていて各時刻のばらつきが大きい）の 3 分の 1 を捨てるので、0.3° にした。
  - 実機は各時刻のばらつきが Gazebo と違うかもしれないので、`mount_scale_yaw.png` を見て閾値を確かめる。

![取付の yaw（各時刻と RANSAC、LiDAR を 5° 回した Gazebo）](dev_log_images/calibration_gazebo_yaw5/mount_scale_yaw.png)

---

## 2026-10-19

### 53. RViz の点群を、その点群の NDT の解で表示する（`/aligned_points`）

- 目的（ユーザー指示）：RViz の `/velodyne_points` は、点群の stamp の時刻の TF map → velodyne で map に直される。
  この TF は ekf_localizer（`publish_trigger: cloud`）の**予測値**（1 つ前の NDT の事後推定値をオドメトリで点群の時刻まで進めたもの）で、
  その点群の NDT の解ではない。NDT の解（事後推定値）で、同じ時刻の点群を表示できるようにする。
- やったこと：
  - pcl_localization（lidar_localization）：位置合わせのあと、入力の点群をその点群の NDT の解（map → LiDAR）で map 座標に直して
    `/aligned_points` に出す（stamp は点群の取得時刻、frame は map。intensity・ring などのフィールドはそのまま）。
    パラメータ `publish_aligned_cloud`（既定 true）。購読者がいるときだけ変換する。fitness で EKF に渡さなかった解でも出す。
  - RViz（`localization2.rviz`）：`/aligned_points`（Aligned points (NDT)）を表示し、`/velodyne_points`（Points (EKF TF)）は既定で表示しない。
  - `plot/plot_prior_posterior.py`：録画の TF（予測値）と `/ndt_pose`（NDT の解）を同じ点群の stamp で比べる。
- 確かめたこと（実機 blue の録画 `blue_spin5_20261016_160557` を地図 `10build_4F_C_20260414.pcd` で再生。NDT の解は録画と平均 1.4 mm で一致）：
  - `/aligned_points` は、同じ stamp の `/velodyne_points` を同じ stamp の `/ndt_pose` で直したものと一致した（192 個を照合。差 0）。点数も同じ。
  - 届くのは点群の stamp から平均 79 ms（最大 170 ms）後（NDT の計算の分）。`/velodyne_points` の表示より遅れる。
  - RViz の画面ではまだ確かめていない。
- 結果（2 つの表示の差。NDT の解 − EKF の予測値、同じ点群の時刻）：

  | 録画 | 点群 | 水平の位置 平均 / 最大 | yaw 平均 / 最大 | 10 m 先の点のずれ 平均 / 最大 |
  |---|---|---|---|---|
  | `blue_spin5`（左右 5 周ずつ → 前進） | 1519 | 3.6 / 37 mm | 0.056 / 1.44° | 30 / 312 mm |
  | `blue_calibration`（推定用の動き） | 1365 | 2.3 / 50 mm | 0.046 / 1.38° | 30 / 260 mm |

  - 普段は 10 m 先で約 3 cm（roll・pitch の差も含む）。大きくずれるのは速度が変わる瞬間（回り始め・右回りへの切り替え・前進の始まり）で、
    予測が遅れるため（yaw 0.6〜1.4°、10 m 先で 0.1〜0.3 m）。

![EKF の予測値と NDT の解の差（blue、spin5）](dev_log_images/prior_posterior_blue_spin5.png)

![EKF の予測値と NDT の解の差（blue、推定用の動き）](dev_log_images/prior_posterior_blue_calibration.png)

### 54. RViz の点群を、EKF の NDT の更新値で RViz 側が座標変換する（`/tf_ndt_update`）

- 目的（ユーザー指示）：53 の NDT の解で直した点群ではなく、EKF が NDT で状態を更新した直後の値（点群の時刻の事後推定値）を配信し、
  RViz 側で点群を座標変換する。
- やったこと：
  - ekf_localizer：`LaggedEkf::stateAfter(m)`（観測 m を適用した直後の状態。遅れて届いた NDT は点群の時刻まで巻き戻して入れるので、
    その時刻の事後推定値になる）を足した。NDT を入れるたびに、その値を TF map → base として `tf_ndt_update`（tf2_msgs/TFMessage、
    stamp は点群の取得時刻）に出す。パラメータ `publish_ndt_update_tf`（`ekf.yaml` は true、コードの既定は false）。
    `/tf` は今まで通り（`publish_trigger: cloud` なら点群の時刻の予測値。NDT の初期値に使うので変えない）。
    テスト `StateAfterIsPosteriorOfThatNdt`（`stateAfter` が、その NDT 以前の観測だけで順に求めた状態・`at(t)` と一致する）を足した。32 個すべて通る。
  - localization_bringup の launch：`use_ekf:=true` のとき RViz の `/tf` を `/tf_ndt_update` に付け替える
    （取付などの静的 TF は `/tf_static` のまま）。RViz の `/velodyne_points` は、点群の stamp の時刻の EKF の NDT の更新値で map に直される。
  - 53 の `/aligned_points` はやめた（lidar_localization の c3669f5 を戻した。RViz の設定も元に戻した）。
- 確かめたこと（`blue_spin5_20261016_160557` を再生。RViz の代わりに `/tf` を `/tf_ndt_update` に付け替えた TF の listener で、
  点群の stamp の map → velodyne が引けるか見た。RViz の画面ではまだ確かめていない）：
  - 受け取った点群 1117 個すべてで引けた。引けるのは点群の stamp から平均 0.13 s 後（95 % 0.25 s、最大 0.66 s）。
    RViz の表示は NDT の計算の分遅れる。
  - この再生はユーザーが同じコンテナで動かしていた Gazebo の自己位置推定と CPU を取り合い、NDT が解いたのは点群の 937 / 1114 個
    （元の録画では 1519 / 1527 個）。NDT が解かなかった点群の時刻の TF は、前後の更新値を補間したものになる。
- 結果（同じ点群の時刻。予測値は `/tf`、NDT の更新値は `/tf_ndt_update`（RViz が使う）、NDT の解は `/ndt_pose`）：

  | 差 | 水平の位置 平均 / 最大 | yaw 平均 / 最大 | 10 m 先の点のずれ 平均 / 95 % / 最大 |
  |---|---|---|---|
  | NDT の更新値 − 予測値 | 6.9 / 61 mm | 0.091 / 2.83° | 44 / 91 / 522 mm |
  | NDT の解 − NDT の更新値 | 0.2 / 1 mm | 0.000 / 0.00° | 2.2 / 5 / 12 mm |

  - blue の R_ndt（σ x 14 mm・yaw 0.20°）が小さいので、NDT の更新値は NDT の解とほぼ同じ（10 m 先の差は roll・pitch・z による）。
    R_ndt が大きいと、更新値は予測値と NDT の解の間になる。
  - 予測値との差は 53（元の録画、平均 30 mm・最大 312 mm）より大きい。この再生は CPU の取り合いで NDT が抜けていたため。

![EKF の予測値・NDT の更新値・NDT の解の差（blue、spin5 の再生）](dev_log_images/ndt_update_tf_blue_spin5.png)

### 55. RViz の既定の視点を、自車両を中心に真上から（地図の向きで固定）にする・RViz の画面の録画

- 目的（ユーザー指示）：RViz の既定の視点を、自車両を中心に真上から見たものにする（画面の向きは地図で固定。ユーザーが選んだ）。
  RViz の画面を録画できるか確かめる。
- やったこと：
  - `localization2.rviz`（lidar_localization）の視点を `TopDownOrtho`（正射影）・Target Frame `base_link`・Scale 30 px/m にした。
    画面は回らず、車両の位置を追いかける（向きは地図のまま）。それまでは `ThirdPersonFollower`（斜め上、Target Frame `base_footprint`。
    実機には `base_footprint` が無い）。`base_link` は Gazebo（`base_footprint` → `base_link` の静的 TF）・実機の両方にある。
  - 録画：ホストは X11（`DISPLAY=:1`）なので、ホストの ffmpeg の `x11grab` で RViz の窓の範囲を録画した
    （コンテナの RViz はホストの X に描いている。コンテナには ffmpeg が無い）。録画は録画 bag の再生（`ROS_DOMAIN_ID=99`）中に行った。
- 結果：
  - `blue_spin5_20261016_160557` の再生で、視点が車両に付いて動き（赤い矢印 `/ekf_pose` が中心）、点群が地図の壁に重なることを確かめた（Global Status OK）。
  - 録画は 92 s・15 fps で 4.8 MB（`results/rviz_topdown_blue_spin5.mp4`）。窓が画面からはみ出している部分は録れない
    （x11grab は画面の範囲を録るので、はみ出す分は範囲を詰めた。重なった他の窓も写る）。

![RViz の真上からの視点（blue、spin5 の再生。録画の 30 s 目）](dev_log_images/rviz_topdown_blue_spin5.png)

### 56. RViz の窓を探して録画するスクリプト（`record_rviz.sh`）

- 目的（ユーザー指示）：55 の手順（ホストの ffmpeg で RViz の窓を録る）を、窓を探すところからスクリプトにする。
- やったこと：localization_tools に `record_rviz.sh`（ホストで実行）を足した。
  - RViz の主窓（題名が「… - RViz」、幅 200 px 以上）を `xdotool` で探す。選び方は、自動（1 つならそれ、複数なら前面の窓）・
    `--new`（この後に開いた窓を待つ）・`--select`（クリック）・`--id`。`--list` で一覧を出す。
  - ffmpeg の x11grab の `-window_id` で窓の中身だけを録る。55 では画面の範囲を録ったので、窓が画面からはみ出すと録れず
    （範囲を詰めた）、他の窓も写った。`-window_id` なら窓に付いていく。
  - `-t` で時間、省くと Ctrl-C まで（Ctrl-C は ffmpeg が受けて書き終え、スクリプトは最後に長さを出す）。出力は断片化した MP4。
- 確かめたこと（ホスト。RViz は `blue_spin5_20261016_160557` の再生や Gazebo のコンテナのもの）：
  - `--list`、自動（窓が 2 つあると一覧を出して止まる）、`--id`、`-t`、Ctrl-C（プロセスグループに SIGINT。5.0 s の動画になった）。
  - `--new`：再生と一緒に開いた RViz を見つけて録り、再生が終わって RViz が閉じたところで止まった。それまでの 89.9 s は再生できる。
  - `--select`（クリック）はまだ試していない。

### 57. Gazebo の地面でオドメトリと真値の速度を比べる（その場の回転 0.5・1.0 rad/s、直進 0.5・1.0 m/s）

- 目的（ユーザー指示）：その場で 5 周の回転（0.5・1.0 rad/s）と 10 s の直進（0.5・1.0 m/s）で、オドメトリ（`/wheelchair/odom`）と
  真値（`/wheelchair/pose` の微分）の速度の時間推移を比べる。車椅子の初期位置は世界の原点・地面の 0.3 m 上（ユーザーが選んだ）。
- やったこと：
  - 初期位置は Gazebo の launch の引数 `x:=0 y:=0 z:=-0.4 yaw:=0` で渡した（Gazebo のファイルは変えていない）。原点は建物の外で、
    床は ground_plane（z −0.7 m、100 m 四方、障害物なし）。建物の 4 階の床は z 11.2 m より上。地図が無いので自己位置推定は起動しない。
  - localization_tools：設定 `drive/config/gazebo_ground.yaml`（上限 v 1.0 m/s・ω 1.0 rad/s で割合がそのまま m/s・rad/s。
    範囲の前を 15 m（この試験だけ。ユーザー指示）、`gazebo_launch_args`・`localization: false`）、動き `drive/profiles_velocity.yaml`
    （`spin5_w05`・`spin5_w10`・`straight_v05`・`straight_v10`。前後に止まる）、`run_test.sh` が設定の `gazebo_launch_args` を
    Gazebo の launch に渡し `localization: false` なら推定を起動しないようにした（`drive_test.py --get`）。図は `plot/plot_odom_truth.py`。
  - 録画は `bags/gazebo/gazebo_ground_{spin5_w05,spin5_w10,straight_v05,straight_v10}`。終わったあと Gazebo を元の初期位置
    （80, 7, 13、yaw 3.14）で起動し直した。
- 結果（動き出しの 2 s 後から止まる指令までの平均）：

  | 動き | 真値 | オドメトリ | 真値 / オドメトリ |
  |---|---|---|---|
  | 回転 0.5 rad/s | 0.448 rad/s（sd 0.005） | 0.493 rad/s（sd 0.011） | 0.907 |
  | 回転 1.0 rad/s | 0.900 rad/s（sd 0.005） | 0.998 rad/s（sd 0.007） | 0.901 |
  | 直進 0.5 m/s | 0.500 m/s（sd 0.002） | 0.500 m/s | 1.000 |
  | 直進 1.0 m/s | 1.000 m/s（sd 0.004） | 1.000 m/s | 1.000 |

  - 回転は真値がオドメトリより約 10 % 遅い（1 周 14.05 s・6.99 s）。建物の床で求めた倍率 0.922〜0.924（16）より小さい。
    床と地面で違う理由は調べていない。0.5 rad/s ではオドメトリが指令の 0.5 からときどき 0.47 前後に下がる（1.0 rad/s では少ない）。
  - 直進の v はオドメトリと真値が一致する。1.0 m/s の立ち上がりではオドメトリが真値より少し先に上がる（車輪の滑り。2026-10-11 に調べた前進の立ち上がりと同じ）。
    向きは 10 s の間に 0.5 m/s で −0.1°、1.0 m/s で −3.5° 変わった（drive_test.py のログ）。

- 図の凡例を `Truth (Avg. 0.448)`・`Odometry (Avg. 0.493)` のように平均（上の表の値）入りにし、図の中央の注記をやめた（2026-10-19、ユーザー指示。`plot_odom_truth.py`）。

![回転 0.5 rad/s](dev_log_images/odom_truth_spin_w05.png)
![回転 1.0 rad/s](dev_log_images/odom_truth_spin_w10.png)
![直進 0.5 m/s](dev_log_images/odom_truth_straight_v05.png)
![直進 1.0 m/s](dev_log_images/odom_truth_straight_v10.png)

### 57. 事後推定値で変換する RViz の画面の録画（blue spin）・rviz2_bag

- 目的（ユーザー指示）：54 の表示（点群を EKF の NDT の更新値 `/tf_ndt_update` で RViz が変換する）の画面を、blue の spin で録画する。
  左右の設定の欄（Displays・Views）は畳む。録画に rviz2_bag（https://github.com/shikishima-TasakiLab/rviz2_bag）を試す。
- rviz2_bag：RViz の中で bag を再生（Player）・記録（Recorder）するパネルで、画面を動画にする機能は無い（コンテナでビルドできることは確かめた）。
  ユーザーの判断で使わず、`record_rviz.sh`（56）で録画した。コンテナからは外した（ホストの `workspace/rviz2_bag` に clone が残る）。
- やったこと：`blue_spin5_20261016_160557` を地図 `10build_4F_C_20260414.pcd` で再生（`ROS_DOMAIN_ID=99`、launch は `rviz:=false`）し、
  RViz を別に `/tf:=/tf_ndt_update` で起動して `record_rviz.sh --new` で録った。
  - RViz の設定は録画用の写し（`localization2.rviz` から Displays・Selection・Tool Properties・Views のパネルを除いたもの）。
    `Hide Left Dock: true`・`Hide Right Dock: true` では、RViz2 は起動時に欄を畳まなかった。既定の `localization2.rviz` は変えていない。
  - rviz2 は SIGINT で終わらなかった（シグナルを受けたログは出るが窓が残る）ので、3 s 後に SIGKILL で止めた。
- 結果：91 s・15 fps・7.9 MB（`results/rviz_ndt_update_blue_spin5.mp4`）。視点は車両（赤い矢印 `/ekf_pose`）に付いて動き、点群は地図の壁に重なる。
  この再生では NDT の fitness の警告は 0 回、`No TF for init_guess` は 14 回（約 1500 個の点群のうち）。

![事後推定値で変換した RViz（blue、spin5 の再生。録画の 45 s 目）](dev_log_images/rviz_ndt_update_blue_spin5.png)

## 2026-10-22

### 58. 環境ファイルの時刻の決め方を `clock_synced` から `stamp_mode`（stamp / receipt / auto）にする

- 目的（ユーザー指示）：`clock_synced: true / false / auto` は真偽値と文字列が混ざり、launch で `stamp / receipt / auto` に読み替えていて分かりにくい。
  ノード（`odom_covariance` の `stamp_mode`、`cloud_stamp_corrector` の `mode`）と同じ名前にする。`receipt` を `wall` にする案もあったが、
  受信したノードの時計（Gazebo では sim time）なので `receipt` のままにした（ユーザーが選んだ）。
- やったこと：localization_bringup：環境ファイル（red・blue・white・gazebo）を `stamp_mode: stamp` にし、launch は値をそのまま
  `odom_covariance` の `stamp_mode` と `cloud_stamp_corrector` の `mode` に入れる（`stamp` のときは `cloud_stamp_corrector` を起動しない。今までと同じ）。
  `clock_synced` が残っていれば、置き換え方（true → stamp、false → receipt、auto → auto）を書いたエラーで止める。README・`docs/node_graph.md`・
  `odom_covariance.py` の説明も直した。lidar_localization：`cloud_stamp_corrector.cpp` のコメントと README（コメントだけでコードは同じ）。
- 結果：コンテナ `test` で `ROS_DOMAIN_ID=99` で launch し、`gazebo`（stamp）は `cloud_stamp_corrector` なし・`odom_covariance` が `stamp_mode: stamp`、
  `stamp_mode: auto`・`receipt` に変えた写しはどちらも `cloud_stamp_corrector` の `mode` と `odom_covariance` の `stamp_mode` が同じ値で起動した。
  `clock_synced: true` と `stamp_mode: wall` は説明付きのエラーで止まった。

### 59. 起動するノードと、全ノードの購読・配信のトピックの名前を環境ファイルで選べるようにする

- 目的（ユーザー指示）：起動するノードを選べるようにし、購読・配信するトピックの名前を全部設定できるようにする。ノードの処理はできるだけ単純にする。
- 決めたこと（ユーザーが選んだ）：環境ファイルの `nodes.<ノード名>` に `enable` と `topics`（ノードの中の名前: 実際の名前）を書く（ノードごと）。
  launch は `topics` をそのまま remap に渡す（つながりごとの表は持たない）。全環境ファイルに全ノードの全トピックを書く。`/tf`・`/tf_static`・`/clock` は変えない。
  止めたノードの出力は録画や別の PC から来るものとして、つなぎ方は変えない。例外は今までと同じ 2 つ（EKF を起動しないと NDT が TF を出す、
  `cloud_stamp_corrector` を起動すると、ほかのノードで点群の入力をその出力に付け替える）。launch 引数 `use_ekf:=`・`rviz:=` は環境ファイルより優先（既定は空）。
- やったこと：localization_bringup：launch（`nodes` を読む。旧 `topics`・`launch_odometry`・`joint_state_odometry`、ノードの書き漏れ、知らないノード名、
  `cloud_stamp_corrector.enable` はエラー）、環境ファイル 4 つ（blue の R・Q などはそのまま）、README・`docs/node_graph.md`。ノードのコードは変えていない
  （ekf_localizer の `*_topic` と whill_odometry の `input_topic_name` は launch が中の名前に固定して remap する）。
  localization_tools：`calibrate.py` のオドメトリのトピックを `nodes.odom_covariance.topics.odom` から読む。`eval/batches` の 4 つから、
  今の `gazebo.yaml` と同じ値の `__env__.topics` を消した（`topics` は launch がエラーにするため）。
- 結果：コンテナ `test`（`ROS_DOMAIN_ID=99`）で、変える前と後の各ノードの購読・配信（`ros2 node info`）を比べ、`env:=gazebo`・`env:=gazebo use_ekf:=false`・
  `env:=red` の 3 つとも同じだった。`stamp_mode: auto` で `cloud_stamp_corrector` が起動し NDT・EKF が `/localization/points` を購読、
  `ndt_pose` などの名前を両側で変えるとつながったまま名前が変わる、`pcl_localization`・`whill_odometry` を止めるとその 2 つだけ起動しない、
  `joint_state_odometry` を起動すると `/wheelchair/joint_states` → `/localization/wheel_odom` になる、のを確かめた。RViz は起動せず、launch が作るノードの
  remap を読んで確かめた（EKF ありで `/tf` → `/tf_ndt_update`、`auto` で `/velodyne_points` → `/localization/points`、`rviz:=true` が環境ファイルより優先）。
  エラーの 7 通りも確かめた。
- 気づいたこと：RViz の設定（lidar_localization の `rviz/localization2.rviz`）の EKFPose は `/ekf/pose` を Pose（PoseStamped）で表示するが、
  配信するノードは無い（ekf_localizer は `/ekf_pose` を PoseWithCovarianceStamped で出す）。直していない。

### 60. ホストのフォルダを整理し、開発ログを GitHub で管理する

- 目的（ユーザー指示）：今後 localization 以外の Docker も使うので、ホストの `Docker/workspace` を `Docker/localization` にまとめる。開発ログなども GitHub で管理する。
- やったこと（2026-10-23）：
  - 構成：`Docker/localization/` に `src/`（開発中のリポジトリ 6 つと MATLAB）、`docker/`（localizer_docker と `data/`）、`results/`（図）、
    `archive/`（`localizer_ekf_docker`）を置いた。`localizer_docker-main`・`localizer_docker_test` はユーザーが消した。
  - `Docker/localization` を `MaeharaTakumi/localization_workspace`（Public）にした。管理するのは `CLAUDE.md`・`dev_log.md`・`gazebo_changes.md`・
    `dev_log_images/`・`repos.yaml`・`clone_repos.sh`・`README.md`。中のリポジトリ・`results/`・地図・動画は `.gitignore` で外した（ユーザー指示）。
  - 開発ログに埋め込む図は `dev_log_images/`（61 枚、12 MB）に写し、埋め込みのパスを書き換えた（ユーザーの案）。
  - localization_tools の `sync.sh pull` の図の行き先を `Docker/localization/results` にした（`42ec148`）。
  - コンテナ `test` を作り直した。録画・地図・図の割り当てが古いパスのままだったため（`docker compose up -d --no-build --force-recreate`）。
    - 作り直す前に、コンテナの中の `src` がホストと同じこと（違いは localization_bringup の説明文 2 つだけで、ホストが新しい）を確かめた。
    - 作り直したあと、`src/` の 4 つを写してビルドし、localization_tools を写した（イメージを作ったときの古い `calib/`・`noise/` は消した）。
      `.bash_history`・`.rviz2` を戻した。
    - `.bashrc`・`fastdds_localhost.xml`・`.bash_aliases` は前と同じだった。
- 確かめたこと：
  - 新しい場所の録画・地図が見える。ekf_localizer のテスト 32 個が通った。
  - ROS 2 のソケットは 127.0.0.1 だけで、TCP なし、239.255.0.1 に参加しない。
  - Gazebo を起動するとオドメトリが届いた（確かめたあと Gazebo は止めた）。

## 2026-10-23

### 61. MATLAB 用に、予測した base の姿勢（50 Hz）と、NDT で更新した直後の LiDAR の姿勢・同じ時刻の点群を出す

- 目的（ユーザー指示）：MATLAB で、後輪の間の中心の姿勢 base_pose を予測で 50 Hz、LiDAR の姿勢 vlp16_pose を NDT で更新した値で購読し、
  点群と同じ時刻の姿勢を組にして使う。今の MATLAB（`CR_debug` の `SensorFetcher`）は `/velodyne_points` と `/ekf_pose` をそれぞれ最新で取っていて、
  時刻がそろう保証がない（Gazebo の `/ekf_pose` は最新のオドメトリの時刻、実機の `/ekf_pose` は点群の時刻の予測値）。
- 決めたこと（ユーザーが選んだ）：型は PoseWithCovarianceStamped、トピックは `/localization/` の下。vlp16_pose は NDT が遅れたときに
  予測値で代わりに出すことはしない（一番単純な方法。NDT が遅れても base_pose は 50 Hz で届く）。点群の出し直しは ekf_localizer に入れる
  （やりやすい方）。録画に base_pose・vlp16_pose を足し、vlp16_points は足さない（中身は `/velodyne_points` と同じ）。
- 先に測ったこと（録画の受信時刻と stamp）：実機 blue の走行中（`blue_spin5`）は、点群が stamp から 15 ms 後に届き、NDT の解は点群が届いてから
  平均 34 ms（95 % 41、最大 122 ms。30 ms 以内は 15 %、50 ms 以内は 99.4 %）。Gazebo（`gazebo_spin5`・`gazebo_slalom`）は平均 37〜43 ms
  （50 ms 以内は 92〜96 %）。53 の「点群の stamp から平均 79 ms」は再生のときの値で、走行中は平均 49 ms。
- やったこと：
  - ekf_localizer：出力を 3 つ足した（どれも `/tf`・`/ekf_pose` の出し方（NDT の初期値）と推定の計算は変えない）。
    - `base_pose`（`base_pose_rate` [Hz]、`ekf.yaml` は 50、コードの既定 0 = 出さない）：`publish_trigger` とは別のタイマーで、最新の状態を
      現在時刻まで予測した map → base と base の 6x6 の共分散（`timer` と同じ計算）。reliable、KeepLast(1)。
    - `vlp16_pose`（`publish_vlp16_pose`）：NDT を入れた直後の状態（`stateAfter`、`/tf_ndt_update` と同じ）の map → LiDAR と J P Jᵀ。
      stamp は点群の取得時刻。reliable、KeepLast(10)。
    - `vlp16_points`（`publish_vlp16_points`）：届いた点群を stamp ごとに `history_length`（1 s）まで持っておき、`vlp16_pose` の直後に
      同じ stamp の点群をそのまま出す。それ以前の点群（NDT が解かなかったもの）は捨てる。reliable、KeepLast(2)。
    - `/ekf_pose`・`/ekf_odom` を作る処理を `lidarPoseMsg`・`basePoseMsg` にまとめた（値は同じ）。README・`docs/ekf_flow.md`。
  - localization_bringup：環境ファイル 4 つの `nodes.ekf_localizer.topics` に `/localization/base_pose`・`vlp16_pose`・`vlp16_points`、`docs/node_graph.md`。
  - localization_tools：`drive/config`（red・blue・white・gazebo・real_in_gazebo）の録画に `/localization/base_pose`・`/localization/vlp16_pose`。
    `eval/replay_outputs.py`（録画全体を `ROS_DOMAIN_ID=99` で再生して出力を録る。実機の録画は環境ファイルの写しを `use_sim_time: true` にして `--clock` で流す）、
    `plot/plot_matlab_outputs.py`（下の確かめと図）。
- 結果：ekf_localizer のテスト 32 個が通った。録画を再生して確かめた（`plot_matlab_outputs.py`）：

  | | Gazebo `gazebo_spin5` | 実機 blue `blue_spin5` |
  |---|---|---|
  | base_pose | 50.0 Hz（間隔 20 ms、最大 30 ms）。stamp から受信まで平均 0.4 ms | 50.0 Hz（最大 35 ms）。平均 0.3 ms |
  | vlp16_pose | 1040 個（`/ndt_pose` と同じ数・同じ stamp）。`/tf_ndt_update` × 取付と一致（差 0）。点群の stamp から受信まで平均 40 ms（95 % 51 ms） | 730 個（同上）。一致。平均 70 ms（再生のため） |
  | vlp16_points | 1040 個。すべてに同じ stamp の vlp16_pose があり、中身は入力の点群と同じ | 499 個。すべてに同じ stamp の vlp16_pose があり、中身は同じ。点群の付かない vlp16_pose が 231 個（ekf_localizer が受け取れなかった点群） |
  | 点群の時刻の base_pose − NDT で更新した直後の値 | 水平 平均 1.0 mm（95 % 1.9、最大 37 mm）、yaw 平均 0.1°（最大 2.8°） | 平均 10.5 mm（95 % 20 mm）。最大 0.9 m・25° は再生で点群が落ちたため |

  - 録画するノードには、姿勢より点群のほうが先に届いたものがある（Gazebo で 1040 個中 259 個、最大 18 ms 先）。購読する側は、2 つの stamp が
    同じときだけ組にし、違えば前回の組を使う。
  - 実機の録画をコンテナの中で再生すると、大きい点群（1 個 0.3 MB）が受け取る側で落ち、NDT が解いたのは 1527 個中 730 個だった。
    新しい出力を止めても同じ（NDT 692 個、予測値と NDT で更新した直後の値の差は最大 2.2 m・26°。`tune/vlp16_check_blue_spin5_off`）で、
    0.5 倍の速さで流しても変わらなかったので、今回の変更によるものではない（走行中の録画では NDT は 1519 個を解いていた）。
  - base_pose は、NDT が届いてその時刻まで巻き戻して入れた直後に、点群の時刻の予測値と更新値の差（上の表）だけ跳ねる。
- まだのこと：MATLAB（`CR_debug`）は変えていない（購読するトピック・`vehicleInfo.sensor` の欄・`Plant` の意味が変わるので、変え方をユーザーに聞く）。

![MATLAB 用の出力：届くまでの時間と、点群の時刻の base_pose と NDT で更新した直後の値の差（Gazebo、spin5 の再生）](dev_log_images/matlab_outputs_gazebo_spin5.png)

## 2026-10-26

### 62. MATLAB（whill_common_matlab）をフォークして git にし、CR_debug で MATLAB 用の出力を購読して組にする

- 目的（ユーザー指示）：手元の MATLAB（`src/whill_common_matlab-main _ndtDebug`、git ではなかった）を自分のリポジトリで管理し、61 の出力
  （後輪間中心の base_pose を予測で 50 Hz、点群の時刻の LiDAR の vlp16_pose）を CR_debug で購読する。
- 決めたこと（ユーザーが選んだ）：`acsl-tcu/whill_common_matlab`（Public、フォーク可）を `MaeharaTakumi/whill_common_matlab` にフォークし、
  ブランチ `cr_debug` に入れる（フォークの main は元のまま）。vlp16_pose は新しい sensor(8) で購読する（sensor(5) にまとめる案は、
  点群と別のフラグになり「点群の無い姿勢」「姿勢の無い点群」の組み合わせができること、個別に止められないこと、
  「1 フラグ = 1 トピック」の決まりが崩れることから採らなかった）。
- やったこと：
  - 手元のフォルダは元の `4cae255`（2026-03-31）に手を加えたものだった（その commit との違いは 3 ファイルの変更と 5 か所の追加）。
    フォルダをその場で git にして（ファイルは動かさない）`4cae255` に合わせ、今の CR_debug をそのまま commit した（`b7ef33f`。`data/` は元の `.gitignore` で外れる）。
    手元の .m は実行権付きで CRLF のものもあるので、このフォルダの `.git` だけで `core.fileMode false` と `* -text`（改行を直さない）にした。
  - CR_debug（`4db08f7`）：LiDAR（sensor(1)）は `/localization/vlp16_points`、Matching（sensor(5)）は `/localization/base_pose`（`Plant` が後輪間中心になる）、
    新しい sensor(8) は `/localization/vlp16_pose`。`SensorFetcher` は 2 つの stamp が同じときだけ組を新しくし、違えば前の組を使う。
    `data.LIDAR_pose`（X〜Yaw・共分散・stamp）、`data.LIDAR_new`（前の周期と違う点群か）を足した。sensor(8) を書いていない main では false として動く。
    sensor(8) だけオンで LiDAR がオフならエラーで止める。main.m に sensor(8) を足した。
  - localization_tools：`matlab/check_cr_debug.m`（MATLAB を `-batch` で動かし、CR_debug のクラスで購読して周期ごとに記録する）、
    `plot/plot_cr_debug_pairs.py`（図）。
- 結果：
  - `checkcode`：変えた 3 ファイルの指摘は、もとからある `Plant = struct(... [.0] ...)` の括弧だけ。
  - Gazebo の録画（`gazebo_spin5`）を `ROS_DOMAIN_ID=99` で再生しながら、ホストの MATLAB R2026a で 70 s 購読した（Gazebo モードと同じ Fast DDS の
    localhost のプロファイル）：20.0 Hz の 1401 周期すべてで組が取れ、点群と LiDAR の姿勢の stamp が違う組は 0。新しい組は 683 個で間隔は
    中央値 100 ms（最大 200 ms。Gazebo の LiDAR は 10 Hz）。`Plant` は毎周期新しい値（base_pose は 50 Hz）。後輪間中心と LiDAR の水平の差は
    中央値 0.169 m（取付 0.17 m）。
- まだのこと：Gazebo を動かした走行（制御を含む）と実機では確かめていない。元の main のその後の 2 つの commit（MATLAB 2026a 対応）は取り込んでいない。

![MATLAB（CR_debug）が受け取った姿勢と組（Gazebo、spin5 の再生）](dev_log_images/matlab_cr_debug_gazebo_spin5.png)

### 63. MATLAB の図（myplotResult）を、後輪間中心の Plant と点群の時刻の LiDAR の姿勢に合わせる

- 目的（ユーザー指示）：62 で `Plant` が LiDAR の姿勢（`/ekf_pose`）から後輪間中心（`/localization/base_pose`）に変わり、LiDAR の姿勢は
  `data.LIDAR_pose` に入るようになったので、記録の図（`+plotter/myplotResult.m`）も合わせる。
- やったこと（whill_common_matlab の `cr_debug`、`009c949`）：
  - `Position`・`Angle`：`Plant`（題は「Base pose (rear axle center)」。`LIDAR_pose` の無い古い記録は「Plant」）。受け取る前の周期（値が 0）を除き、
    yaw を ±π で折り返さないようにつないだ（`SensorFetcher` の角度の補正は 1 つ前の値に合わせるだけで、折り返しが残っていた）。
  - 足した図：`Position_LiDAR`・`Angle_LiDAR`（新しい組を受け取った周期の `LIDAR_pose`。横軸は受け取った周期の時刻）、`Trajectory`
    （後輪間中心と LiDAR の平面の軌跡）、`LiDAR_pair_interval`（新しい組の間隔。点群の stamp の差）。
  - NDT の図は、`NDT_info` を受け取った周期だけ使う（周期ごとに `RawData` のフィールドがそろわないと `cat` で落ちていた）。
    `SensorFetcher` は `data.NDT_info` を最初から `[]` にして、どの周期も同じフィールドにした。
  - 線は実線で色を指定（`yyaxis` で Y が破線になっていた）、後に描く線ほど細く、枠は黒。
  - localization_tools：`matlab/check_cr_debug_plot.m`（main.m と同じ流れで記録し、`DataPlotter`・`myplotResult` まで描く。指令は配信しない）。
- 結果：Gazebo の録画（`gazebo_spin5`）を `ROS_DOMAIN_ID=99` で再生しながら 50 s（998 周期）記録して描いた。9 枚とも描け、
  後輪間中心はその場の回転の間ほぼ動かず（数 mm）、LiDAR はその周りを半径 0.17 m で回る。yaw は後輪間中心と LiDAR で同じように増える。
  新しい組の間隔はほぼ 100 ms（落ちたところで 200〜300 ms）。2026-10-19 の記録（`data/20261019/20261019_041954` の写し）も描けた
  （`LIDAR_pose` が無いので LiDAR の図は描かない）。`checkcode` の指摘は、もとからある使わない引数 `cfg` だけ。
- 気づいたこと：確かめている間、コンテナ `test` でユーザーの自己位置推定（RViz 付き、`ROS_DOMAIN_ID` は別）が動いていた。再生とは混ざらないが、
  CPU は取り合っていた可能性がある（NDT のノードが CPU 394 %）。

![MATLAB（myplotResult）の図：Plant（後輪間中心）と LIDAR_pose（Gazebo、spin5 の再生）](dev_log_images/matlab_cr_debug_myplot_gazebo_spin5.png)

### 64. MATLAB で点群地図と取得点群の動画を作る（myplotPointCloudVideo）

- 目的（ユーザー指示）：実験データの `ndt/20261016/20261016_151938_搭乗/myplotPointCloudVideo.m` を参考に、記録から動画を作る処理を足す。
  参考のスクリプトは `Plant`（当時は `/ekf_pose`、LiDAR の姿勢）でその周期の最新の点群を地図座標系に直していて、点群と姿勢の時刻がそろっていなかった。
- やったこと（whill_common_matlab の `cr_debug`、`58f3e47`）：
  - `+plotter/myplotPointCloudVideo.m`：点群は同じ stamp の `LIDAR_pose`（62）で地図座標系に直す（同じ点群のあいだは直さずに前のフレームのまま）。
    自己位置の矢印と軌跡は `Plant`（後輪間中心）、LiDAR の位置も点で描く。`LIDAR_pose` の無い古い記録は、これまでどおり `Plant` で直す。
    表示する高さの範囲は、その時刻の LiDAR の高さから −1.0〜+1.2 m（床と天井を除く。参考の絶対値 −1.4〜1.8 m は Gazebo の地図（床の高さ約 12.3 m）では合わないため）。
    動画は `result/video/pointcloud_map.avi`（Motion JPEG、20 fps、MATLAB の周期の時刻に合わせてフレームを繰り返す。参考と同じ）。
    線と点の色は dataviz の参照パレット、枠は黒。
  - `main.m`：`makeVideo`（既定 true）と `mapFile`（既定は Gazebo の地図 `docker/data/map/SC10_4_0.05.pcd`。空か無いファイルなら点群だけ）を足し、最後に呼ぶ。
  - localization_tools：`matlab/check_cr_debug_plot.m` で動画も作る（地図は環境変数 `MAP`）。
- 結果：63 の記録（Gazebo の `gazebo_spin5` の再生、50 s）から 888 フレーム（1200 x 760）、2026-10-19 の記録の写しから 449 フレームの動画ができた
  （2 つで約 1.5 分）。新しい記録では、その場で回っている間も点群が地図の壁に重なる。前の記録では、回っている間に点群が地図からずれて
  二重に見える（点群と姿勢の時刻のずれ）。`checkcode` の指摘はなし。
- 動画：`results/matlab_outputs/video/`（`cr_debug_gazebo_spin5.avi`・`old_20261019_041954.avi`。git の外）。

![MATLAB の動画のフレーム：直した後（左・中、回転中）と前の記録（右、回転中）](dev_log_images/matlab_cr_debug_video_frames.png)

### 65. 点群の古さ（現在時刻 − 点群の stamp）の図、動画の車両中心、録画の再生から MATLAB の図までを 1 回で行うスクリプト

- 目的（ユーザー指示）：(1) MATLAB が使う点群が何秒前のものかの時間推移を描く。(2) 動画に車両中心（ユーザーの答え：後輪間中心）を描く。
  (3) 録画を再生して自己位置推定・MATLAB・図までを行えるようにする。
- やったこと：
  - whill_common_matlab（`cr_debug`、`47e66df`）：
    - `ROS2CommManager`：データを受け取った直後の ROS の時刻を `data.Now` に入れる（`ros2time(node,"now")`）。Gazebo（mode 2）と
      `cfg.useSimTime`（録画の再生）は、MATLAB のノードの `use_sim_time` を true にして `/clock` の時刻にする（`setParameter` で効くことを確かめた）。
      実機はこの PC の時刻（ラズパイと時刻同期している）。
    - `myplotResult`：`LiDAR_age`（`data.Now` − 使った点群の stamp。周期ごとの線と、新しい組を受け取った周期の点。凡例に平均）。
    - `myplotPointCloudVideo`：車両中心（後輪間中心）を黒い点で描く（矢印は向き、緑の点は LiDAR）。
  - localization_tools：`matlab/replay_matlab.sh`（ホストで実行。MATLAB を先に起動して購読ができたら（`READY_FILE`）、コンテナで録画を再生し
    （`replay_outputs.py`。新しく `RECORD=0` で出力を録らない）、新しい組が `STOP_IDLE`（既定 5）秒来なくなったら MATLAB が止まって
    `DataPlotter`・`myplotResult`・`myplotPointCloudVideo` を作る）。`check_cr_debug_plot.m` に `MODE`（3 で実機のトピック）・`COLOR`・`SIM_TIME`・
    `STOP_IDLE`・`READY_FILE` を足した。
- 結果（`replay_matlab.sh`。記録・図・動画は `results/matlab_outputs/replay_*`、git の外。記録の .mat は点群を含むので 0.8〜1.2 GB）：

  | 録画 | かかった時間 | MATLAB の周期 | 動画 | 点群の古さ 周期ごと / 新しい組を受け取った周期 |
  |---|---|---|---|---|
  | Gazebo `gazebo_spin5`（106 s） | 5 分 13 秒 | 2429 | 2197 フレーム（録画の全体） | 平均 85 ms / 59 ms |
  | 実機 blue `blue_spin5`（77 s） | 4 分 26 秒 | 1848 | 1624 フレーム | 平均 207 ms / 86 ms |

  - Gazebo は LiDAR が 10 Hz なので、点群の古さは MATLAB の周期（20 Hz）ごとにのこぎり状に増える（新しい組を受け取ったときの約 60 ms は NDT の計算と受け取りの待ち）。
  - 実機の録画は、コンテナの中の再生で大きい点群が落ちるので（61）、新しい組の間隔が最大 1.4 s 空き、点群の古さも大きい。base_pose にも跳ねがある。
    走行中の値ではない。MATLAB は実機と同じ設定（mode 3、reliable・Depth 1）で購読し、`/localization_debug`・`base_pose` の「メッセージが失われました」の
    警告が 16 回出た（Depth 1 で古いものが置き換わったもので、最新を読む使い方には影響しない）。
- 気づいたこと：MATLAB の DataLogger は 10000 周期（20 Hz で 500 s）を超えると古い記録を上書きするので、長い録画は途中から残らない。

![点群の古さ（左）と車両中心を描いた動画（右）。上：Gazebo、下：実機 blue の再生](dev_log_images/matlab_replay_age_video.png)

### 66. コンテナの中で録画を再生すると、実機の点群が半分ほど届かない理由

- 目的（ユーザーの質問）：61・65 で「コンテナの中で再生すると大きい点群が落ちる」と書いたことの中身を確かめる。
- やったこと：コンテナ `test`（`ROS_DOMAIN_ID=99`）で点群（`/velodyne_points`）だけを 35 s 再生し、何もしない受け手（中身を読まない）を
  best effort と reliable の 2 つ置いて、届いた数を数えた。ホストのソケットの受信バッファ（`net.core.rmem_default`・`rmem_max`）と、
  ROS 2（Fast DDS）の設定（`/root/fastdds_localhost.xml`）、録画の QoS を見た。
- 結果：

  | 録画 | 点群 1 個 | best effort | reliable |
  |---|---|---|---|
  | 実機 blue `blue_spin5` | 314 kB | 345 個（51 %） | 681 個（全部） |
  | Gazebo `gazebo_spin5` | 151 kB | 339 個（98 %） | 345 個（全部） |

  - ROS 2 は 127.0.0.1 の UDP だけで通信する設定（共有メモリは使わない）なので、点群は受け手ごとに UDP で送られ、64 kB ごとの断片に分かれる。
    受信バッファは 212992 B（208 kB）で、`rmem_max` も同じなので、これより大きくできない。
  - 同じ PC の中では断片がほぼ一度に届くので、208 kB を超える実機の点群（314 kB）は、受け手が読み出す前にバッファからあふれた断片が捨てられる。
    best effort の受け手（NDT・ekf_localizer・Gazebo モードの MATLAB）は再送がないので、断片が 1 つでも欠けると点群ごと失う。
    reliable の受け手（実機モードの MATLAB・録画）は再送で全部受け取る（再送の分遅れる）。Gazebo の点群（151 kB）はバッファに収まるのでほとんど落ちない。
  - 実機の走行中は、点群はラズパイから LAN で届き、NDT は 1527 個中 1519 個を解いていた（61）。LAN の速さで断片が少しずつ届くためと考えられる（確かめていない）。
- 気づいたこと：62 で、実機の MATLAB は ekf_localizer が出し直す `/localization/vlp16_points`（314 kB）を同じ PC の UDP で受け取るようになった。
  実機モードの MATLAB は reliable なので失わないが、再送の分だけ遅れることがある。受信バッファを大きくする（`sysctl` の `net.core.rmem_max`・
  `rmem_default`。システムの設定なのでユーザーが行う）と、再生でも走行中でも防げる見込み。

![同じ PC の UDP で届いた点群の割合（35 s の再生）](dev_log_images/cloud_drop_udp.png)

### 67. ソケットの受信バッファを 8 MB にして、実機の録画の再生と MATLAB を確かめ直す

- 目的：66 の原因（受信バッファ 208 kB に実機の点群 314 kB が収まらない）を、受信バッファを上げて直せるか確かめる。
- やったこと：ユーザーがホストで `sudo sysctl -w net.core.rmem_max=8388608 net.core.rmem_default=8388608` を実行した（Claude Code の中のシェルからは
  「no new privileges」で sudo が動かないので、アプリの外の端末で）。コンテナ `test` もホストのネットワークなので同じ値になる（確かめた）。
  そのあと、66 と同じ点群だけの再生、`replay_outputs.py`（出力を録る）、`replay_matlab.sh` を実機 blue の録画（`blue_spin5`）で流し直した。
- 結果：

  | | 受信バッファ 208 kB（66・65・61） | 8 MB |
  |---|---|---|
  | 点群だけの再生で届いた数（best effort / reliable） | 実機 345 / 681、Gazebo 339 / 345 | 実機 699 / 699、Gazebo 345 / 345 |
  | NDT が解いた点群 | 730 / 1527 | 1515 / 1527（走行中の録画は 1519） |
  | vlp16_pose が点群の stamp から届くまで | 平均 70 ms | 平均 45.5 ms（95 % 62 ms。走行中は 49 ms） |
  | vlp16_points に組が無い vlp16_pose | 231 | 0（1515 個すべて組で、中身は入力と同じ） |
  | 点群の時刻の base_pose − NDT で更新した直後の値 | 最大 914 mm・25° | 平均 4.0 mm・最大 23 mm、yaw 最大 1.3° |
  | MATLAB（`replay_matlab.sh`、mode 3）の点群の古さ 周期ごと / 新しい組 | 平均 207 / 86 ms | 平均 70 / 68 ms |
  | MATLAB の新しい組の間隔 | 最大 1.4 s | ほぼ 50 ms（MATLAB の 1 周期に 2 個届いたときは 100 ms） |
  | MATLAB の「メッセージが失われました」 | 16 回 | 0 回 |

  - 受信バッファを上げると、録画の再生でも走行中とほぼ同じになった。実機の録画の再生も、比べるのに使える。
  - MATLAB の点群の古さは、LiDAR と MATLAB がどちらも 20 Hz で同期していないので、数秒ごとにずれながら 40〜100 ms の間を動く。
- 注意：`sysctl -w` は再起動すると元に戻る（`/etc/sysctl.d/` にはまだ書いていない）。上げる前から動いているノードは古い大きさのままなので、起動し直す。
  実機の PC でも、MATLAB が同じ PC の UDP で `/localization/vlp16_points` を受けるので、同じ設定にしておくのがよい。

![受信バッファ 208 kB（上）と 8 MB（下）の、実機 blue の録画の再生での MATLAB の点群の古さ・新しい組の間隔・軌跡](dev_log_images/replay_blue_spin5_buffer_compare.png)

### 68. publish_trigger と MATLAB 用の 3 つの出力をやめ、/tf（50 Hz）を MATLAB が ros2tf で引く

- 目的（ユーザー指示）：ekf_localizer の `publish_trigger` をやめて決まった周期で `/tf` を出し、`/localization/base_pose`・`vlp16_pose`・`vlp16_points` を
  やめる。MATLAB は `/velodyne_points` をそのまま使い、後輪間中心は最新の `/tf`、LiDAR の位置は点群の stamp の時刻の `/tf` と `/tf_static` で求める。
- 決めたこと（ユーザーが選んだ）：周期は `predict_rate` 50 Hz（オドメトリと同じ。点群は stamp から約 15 ms で届くので待っても 5 ms ほど。
  Gazebo の `/clock` は 10 ms 刻みなので 100 Hz が上限）。`/tf_ndt_update`（RViz）は残す。MATLAB は点群の stamp の時刻の TF がまだ無ければ待たずに
  前の組を使い、次の周期に引き直す。確かめに使うプログラムは新しい形に書き直す。前後は Gazebo と実機 blue を 4 回ずつ再生して比べる。
- やったこと：
  - ekf_localizer：`publish_trigger`（`cloud`・`update`）、`base_pose_rate`・`publish_vlp16_pose`・`publish_vlp16_points` と点群を持っておく処理を消し、
    `predict_rate`（`ekf.yaml` 20 → 50 Hz）のタイマーだけで TF・`/ekf_pose`・`/ekf_odom` を出す。点群は `time_source: receipt` のときだけ購読する。README・`docs/ekf_flow.md`。
  - localization_bringup：環境ファイル 4 つから `publish_trigger`（実機 `cloud`、Gazebo `update`）と 3 つのトピックを消した。`docs/node_graph.md`。
  - whill_common_matlab（`cr_debug`）：`ROS2CommManager` が `ros2tf` を作って `SensorFetcher.setTfTree` で渡す。sensor(1) は `/velodyne_points`、
    sensor(5)（Matching）は最新の map → base（Gazebo `base_footprint`、実機 `base_link`）、sensor(8) は点群の stamp の時刻の map → velodyne
    （`canTransform` で確かめてから `getTransform`。引けなければ `data.LIDAR_waiting`）。`LIDAR_pose` から共分散が無くなった。
  - localization_tools：`eval/replay_outputs.py` は `/tf`・`/tf_static`・`/tf_ndt_update`・`/ndt_pose`・`/ekf_pose`・`/localization_debug` を録る。
    `plot/plot_matlab_outputs.py` を書き直した（`/tf` の周期、点群の stamp より後の TF が届くまでの時間、点群の stamp の時刻の `/tf`（補間）に取付を
    掛けた事前推定値と NDT の解・NDT で更新した直後の値・真値の差。`compare` で前後の表と分布の図）。`plot_prior_posterior.py` は `/tf` を補間して引く。
    `check_cr_debug*.m`・`plot_cr_debug_pairs.py`、`drive/config` の録るトピック（3 つの代わりに `/tf_ndt_update`）、README。
- 結果：ekf_localizer のテスト 32 個が通った。`gazebo_spin5`・`blue_spin5` を変える前（Gazebo は update、実機は cloud）と後（50 Hz）で 4 回ずつ再生した
  （平均、括弧は 4 回の幅。実機の録画の再生は 8 MB の受信バッファ）：

  | | Gazebo 前 | Gazebo 後 | blue 前 | blue 後 |
  |---|---|---|---|---|
  | `/tf` の周期 | 50 Hz（オドメトリの時刻） | 50 Hz | 19.8 Hz（点群の stamp） | 50 Hz |
  | 点群の stamp より後の TF が届くまで | 平均 10.7・最大 26.7 ms | 10.2・25.4 ms | 15.5・22.5 ms | 10.2・22.4 ms |
  | NDT の解（点群の stamp から） | 平均 45.8 ms（42〜54） | 37.4 ms | 40.0 ms | 40.9 ms |
  | 事前推定値 − NDT の解（水平） | 平均 7.0（6.0〜7.4）・最大 99 mm | 2.2（1.7〜3.2）・95 mm | 3.53・18.2 mm | 3.72・23.8（18〜29）mm |
  | 事前推定値 − NDT の解（yaw） | 平均 0.17・最大 4.0° | 0.09・3.2° | 0.05・0.71° | 0.06・1.02° |
  | 事前推定値 − NDT で更新した直後の値（水平） | 平均 6.9・最大 98 mm | 1.5・65 mm | 3.35・17.6 mm | 3.54・23.2 mm |

  - Gazebo の真値との差（`compare_run.py eval`、`/ekf_pose` の stamp の時刻）：xy 6.0 → 2.5 mm、z 10.3 → 7.1 mm、yaw 平均 0.23 → 0.18°、
    切り替え時の yaw 1.01 → 0.88°、実時間の yaw 0.70 → 0.61°。MATLAB が点群に使う事前推定値の真値との差は yaw 0.22 → 0.18°
    （水平は地図と Gazebo の座標のずれ約 45 mm を含む）。Gazebo は良くなった。
  - 実機 blue は少し悪くなった（事前推定値 − NDT の解の平均 +5 %、最大 18 → 24 mm・yaw 0.71 → 1.02°）。cloud は点群が届いた時点（stamp から約 15 ms）で、
    それまでのオドメトリを入れて点群の時刻の値を計算していたが、50 Hz の TF はその時刻に出した予測値の補間なので、使える情報が少ない。
    点群の stamp の時刻の TF が引けるのは約 5 ms 早くなった。cloud の前の再生は 4 回とも同じ値だった（決まった順で処理される）。
  - MATLAB（`matlab/replay_matlab.sh`、`ros2tf`）：
    Gazebo は 2430 周期で新しい組 1025（点群の stamp と姿勢の stamp は全部一致）、TF を待った周期 145、点群の古さは新しい組で平均 31.6 ms
    （67 の vlp16_points のころは 59.3 ms）。実機 blue は 1854 周期で新しい組 1485（67 は 1433）、待った周期 5、点群の古さ 46.4 ms（67 は 65.2 ms）。
    新しい組の間隔が中央値の 1.5 倍を超えたのは blue で 28 回（67 は 72 回。MATLAB の 1 周期に点群が 2 個届いて上書きされたもの）。
    図・動画も前と同じく作れた（`results/matlab_outputs/replay_tf_*`）。
- 気づいたこと：確かめる前に、コンテナ `test` で動いていたユーザーの自己位置推定（env:=gazebo、RViz 付き）をユーザーの許可を得て止めた（起動し直していない）。

![MATLAB が /tf から引く値の前後（Gazebo spin5、4 回ずつ）：点群の stamp より後の TF が届くまでの時間、事前推定値 − NDT の解](dev_log_images/tf_compare_gazebo_spin5.png)

![同じ比較（実機 blue spin5、前は publish_trigger: cloud）](dev_log_images/tf_compare_blue_spin5.png)

![MATLAB の点群の古さ（実機 blue spin5 の再生、/velodyne_points と ros2tf）](dev_log_images/matlab_tf_lidar_age_blue_spin5.jpg)

### 69. RViz も /tf をそのまま読む（/tf_ndt_update への付け替えをやめる）

- 目的（ユーザー指示）：RViz の `/tf` を `/tf_ndt_update` に付け替えるのをやめ、MATLAB と同じく、点群と LiDAR の位置は点群の stamp の時刻の `/tf`
  （ekf_localizer の 50 Hz の予測値の補間）、後輪間中心（視点）は最新の `/tf` で表示する。`/tf_ndt_update` は録画と評価のために出し続ける。
- やったこと（localization_bringup）：`localization.launch.py` の RViz の付け替え（53 で足したもの）を消した。RViz の設定は変えていない
  （PointCloud2 は点群の stamp の時刻の TF で Fixed Frame `map` に直し、視点の Target Frame `base_link` は最新の TF を使うのが RViz の標準の動き）。
  環境ファイルの `tf_ndt_update` の説明、README、`docs/node_graph.md`（Gazebo・実機の図で ekf_localizer → RViz を `/tf` に、`/tf_static` → RViz を足した）。
- 確かめたこと（`gazebo_spin5` を `ROS_DOMAIN_ID=99` で再生し、68 の再生と同じ環境ファイルの写しで RViz 付きで起動）：
  - `/tf` の購読は 3 つ（NDT・ekf_localizer・RViz の transform listener）、`/tf_ndt_update` の購読は 0。
  - RViz のログの「Message Filter dropping message」は 1 回だけで、最初の点群（ekf_localizer がまだ TF を出す前）。
  - 回転中も点群は地図の壁に重なって表示された（`results/rviz/rviz_tf_gazebo_spin5.mp4`、localization_tools の `record_rviz.sh`）。
  - 表示に使う値は 68 の事前推定値と同じなので、NDT で更新した直後の値との差は 68 の表のとおり（実機 blue の再生で水平平均 3.5・最大 23 mm、
    yaw 最大 1.0°。yaw 1.0° は 10 m 先の点で約 18 cm）。53 で付け替えた理由（速度が変わる瞬間に点群がずれて見える）は、この大きさで戻る。

![RViz の表示（Gazebo spin5 の再生、/tf をそのまま読む）：左に向いたときと、回転中の別の向き](dev_log_images/rviz_tf_gazebo_spin5_frames.png)

### 70. /tf_ndt_update と RViz の EKFPose（/ekf/pose）をやめる

- 目的（ユーザー指示）：使っていないトピック `/tf_ndt_update`（69 で RViz が使わなくなった）と `/ekf/pose`（RViz の EKFPose の表示。配信するノードが無い）をやめる。
- やったこと：
  - ekf_localizer：`publish_ndt_update_tf` と `tf_ndt_update` を出す処理を消した（`ekf.yaml`・README・`docs/ekf_flow.md` も）。
    `LaggedEkf::stateAfter`（NDT を入れた直後の状態）は単体テスト（`test_lagged_ekf`）とともに残した。
  - lidar_localization：`rviz/localization2.rviz` から EKFPose の表示を消した。
  - localization_bringup：環境ファイル 4 つから `tf_ndt_update` と RViz の `/ekf/pose` を消した。`docs/node_graph.md`。
  - localization_tools：`drive/config` の録るトピックと `eval/replay_outputs.py` から `/tf_ndt_update` を外した。`plot_matlab_outputs.py`・`plot_prior_posterior.py` は
    `/tf_ndt_update` のある古い録画（53〜69）ではそのまま差を描く。`plot_prior_posterior.py` は取付を `/tf_static` をたどって求めるようにした
    （直接 base → velodyne が無い Gazebo の録画で落ちていた。前からのこと）。
- 確かめたこと：ekf_localizer のテスト 32 個が通った。`gazebo_spin5` を `ROS_DOMAIN_ID=99` で再生し RViz 付きで起動して、トピックの一覧に
  `/tf_ndt_update` が無く、RViz の購読は `/clock`・`/current_pose`・`/initial_map`・`/velodyne_points` だけ（`/ekf/pose` が無い）、`/tf` は約 49 Hz。
  `replay_outputs.py` → `plot_matlab_outputs.py`・`plot_prior_posterior.py` も動いた（事前推定値 − NDT の解は水平平均 2.4 mm、68 の後と同じ程度）。
  前の録画（`tfcmp_before_blue_1`）の `plot_prior_posterior.py` の値は変わらない。

### 71. ekf_localizer の publish_tf をやめ、TF を常に配信する

- 目的（ユーザー指示）：ekf_localizer の設定 `publish_tf` を廃止し、TF map → base を常に配信する（使い方は `use_ekf:=false` で ekf_localizer ごと止めるだけ。NDT の `publish_tf` は launch が `use_ekf` で決めるのでそのまま）。
- やったこと：ekf_localizer の `publish_tf`（パラメータ・`ekf.yaml`・README・`docs/ekf_flow.md`）を消し、`publish` で毎回 `/tf` を出す。ほかのリポジトリの環境ファイル・候補に ekf_localizer の `publish_tf` は無かった。
- 確かめたこと：ekf_localizer のテスト 32 個が通った。Gazebo で `env:=gazebo` を起動し、`tf2_echo map base_footprint` で TF が出ていること、起動ログに `publish_tf` が無いことを確かめた。

## 2026-10-27

### 72. TF を周期の刻みの stamp で先まで送る（ekf_localizer の tf_future_steps・tf_past_steps）

- 目的（ユーザー指示）：NDT・MATLAB・RViz が点群の stamp の時刻の TF を、待たずに必ず引けるようにする。今の TF は stamp が今の時刻なので、
  点群の stamp より後の TF が届くまで（stamp から平均約 10 ms・最大約 25 ms。68）、NDT は待ち、MATLAB は前の組で代えていた。
- 先に確かめたこと：同じ stamp の TF を後から送ると、tf2（コンテナの Humble。NDT・RViz と同じ BufferCore）でも、ホストの MATLAB R2026a の `ros2tf` でも、
  後から届いた値で置き換わる。前の stamp の TF も後から差し込まれて補間に使われ、1 つのメッセージに入れた複数の stamp も別々に溜まる。
  最新より後の時刻は引けず、時刻を指定しない最新は stamp が一番大きいもの。違う stamp で「今」と「未来」を混ぜると、古い予測が補間に混ざる。
- やったこと（ユーザーと決めた設計）：
  - ekf_localizer：パラメータ `tf_future_steps`（F）・`tf_past_steps`（P）（既定 0 で今と同じ）。F ≥ 1 なら、TF の stamp を周期 T = 1 / `predict_rate`
    の刻み k·T（整数のナノ秒。`tf_grid.hpp` の `tfGridStamps`）にそろえ、毎周期、今以前の最後の刻み k0 について k0 − P + 1 〜 k0 + F の刻みを
    1 つの `/tf` メッセージで送る。値は `LaggedEkf::at(k·T)`（その刻み以前の観測を入れた状態をその刻みまで予測した値。ロールバックの処理は前からある）。
    同じ刻みは周期ごとに送り直して置き換える。初期化より前と履歴の起点より前の刻みは送らない。`/ekf_pose`・`/ekf_odom` は今まで通り今の時刻の 1 個。
    タイマーの周期も同じ整数のナノ秒にした。P·T が `history_length` 以上なら縮め、F + P が 10 を超えたら警告する（1 フレームに収める目安）。
  - localization_tools：`eval/replay_outputs.py`・`matlab/replay_matlab.sh` に環境変数 `PARAMS`（ノードのパラメータの上書き）。
    `plot/plot_matlab_outputs.py` は同じ stamp の `/tf` を扱い（stamp ごとに最後の値。`--input <入力の録画>` で、点群が届いた時刻に購読側が持っていた値と、
    点群が届いてから TF が揃うまでの時間 `tf_wait_receipt`・待った割合 `waited`）、比較の図の待ち時間は符号のまま描く。
  - 環境ファイルは変えていない（F = 0。F・P を決めるのはユーザー）。
- 結果：ekf_localizer のテスト 39 個が通った（`tfGridStamps` の 5 個と、`at` が初期化前・起点より前を見分けられることの 1 個を足した）。
  `gazebo_spin5`・`blue_spin5` を今（F = 0）と F = 2・P = 1 で 1 回ずつ再生した（`replay_outputs.py`、MATLAB は `replay_matlab.sh`）。
  `/tf` の stamp はすべて 20 ms の倍数で、1 メッセージに 3 個、各刻みを 3 回送っていた。

  | | Gazebo 今 | Gazebo F2・P1 | blue 今 | blue F2・P1 |
  |---|---|---|---|---|
  | 点群の stamp → その後の TF が届く | 平均 10.2・最大 25.3 ms | −30.4・−19.7 ms | 10.3・24.7 ms | −26.7・−11.4 ms |
  | 点群が届いた時点で TF が無かった割合 | 90 % | 0 %（最初の 2 個だけ） | 27 % | 0 %（最初の 1 個だけ） |
  | NDT の解（点群の stamp から） | 平均 38.4 ms | 24.7 ms | 40.7 ms | 38.6 ms |
  | 事前推定値 − NDT の解（水平） | 平均 3.3・最大 74 mm | 2.5・80 mm | 3.7・31 mm | 3.8・30 mm |
  | 事前推定値 − NDT の解（yaw） | 平均 0.12・最大 2.9° | 0.10・3.0° | 0.06・1.2° | 0.06・1.2° |
  | 事前推定値 − 真値（yaw） | 平均 0.20° | 0.19° | - | - |
  | MATLAB：TF を待った周期（最初の組の後） | 127（全体 145） | 0（全体 19） | 5 | 0 |
  | MATLAB：新しい組・その点群の古さ | 1025・31.6 ms | 1026・30.3 ms | 1485・46.4 ms | 1484・45.4 ms |

  - 点群が届いた時点で、その stamp を挟む TF がもう揃っている（最初の 1 秒の EKF の初期化前を除く）。Gazebo は点群が stamp から約 2 ms で届くので、
    今は NDT が約 8 ms 待っていて、それがなくなって NDT の解が約 14 ms 早くなった。blue は点群が約 15 ms で届くので、待つのは 27 % だった。
  - 事前推定値の精度は今と同じ程度（1 回ずつなので差はばらつきの範囲）。P = 1 で過ぎた刻みを送り直すので、情報が古くならない。
  - 最新を引く側（MATLAB の今の姿勢 `Plant`、RViz の視点）には 20〜40 ms 先の予測が渡る。MATLAB の図・動画は作れた（`results/matlab_outputs/replay_tfgrid_f2p1_*`）。

![TF の刻みで先まで送ったときの比較（Gazebo spin5）：点群の stamp からその後の TF が届くまで、事前推定値 − NDT の解](dev_log_images/tfgrid_gazebo_spin5.png)

![同じ比較（実機 blue spin5）](dev_log_images/tfgrid_blue_spin5.png)

### 73. 環境ファイルを tf_future_steps 2・tf_past_steps 1 にした

- 目的：72 の刻みの TF を運用で使う（ユーザー指示）。
- やったこと：localization_bringup の `param/env/{gazebo,red,blue,white}.yaml` の `parameters.ekf_localizer` に `tf_future_steps: 2`・`tf_past_steps: 1`。
  `ekf.yaml` の既定は 0 のまま（環境ファイルを使わない起動は今まで通り）。
- 結果：4 つの環境ファイルで launch し（`ROS_DOMAIN_ID=99`）、`ros2 param get` で 2・1、起動ログに
  「ekf TF on the 0.020000 s grid: 2 future step(s), 1 past step(s) resent」が出ることを確かめた。再生の結果は 72 の F2・P1 の列。
  実機での走行はまだ確かめていない。

## 2026-11-05

### 74. ekf_localizer の状態に v_z・omega_roll・omega_pitch を足す（11 状態）

- 目的（ユーザー指示）：z・roll・pitch にも速度を持たせ、各軸が独立した運動方程式にする。
- 運動方程式（ユーザーと決めた。各軸は独立、v_z は地図の z の速度、omega_roll・omega_pitch はオイラー角の変化率）：
  状態 x = [x, y, z, roll, pitch, yaw, v_xy, v_z, omega_roll, omega_pitch, omega_yaw]ᵀ（v → v_xy、omega → omega_yaw に名前を変えた。
  v_xy は水平面の前向きの速さで、後退は負）。

  ```
  連続時間                      離散時間（dt。中点法）
  dx/dt     = v_xy cos(yaw)       yaw_m = yaw + omega_yaw dt / 2
  dy/dt     = v_xy sin(yaw)       x     += v_xy dt cos(yaw_m)、y += v_xy dt sin(yaw_m)
  dz/dt     = v_z                 z     += v_z dt
  droll/dt  = omega_roll          roll  += omega_roll dt
  dpitch/dt = omega_pitch         pitch += omega_pitch dt
  dyaw/dt   = omega_yaw           yaw   += omega_yaw dt
  速度 5 つはランダムウォーク     速度 5 つはそのまま
  ```

  z・roll・pitch は線形で速度は区間の中で一定なので、中点法でも厳密な積分と同じ。ヤコビアンは今までの成分に F(z, v_z) = F(roll, omega_roll) =
  F(pitch, omega_pitch) = dt を足したもの。
- やったこと：
  - ekf_localizer：`EkfCore::kN` を 11、添字を `kVxy`・`kVz`・`kOmegaRoll`・`kOmegaPitch`・`kOmegaYaw`（`kV`・`kOmega` から。頭の `k` は Google C++ Style Guide の定数の印）。
    `propagate`・`transitionJacobian`・オドメトリの観測（[v_xy, omega_yaw] のまま）・`Q`・`P_init`（11 要素）・起動ログ・README・`docs/ekf_flow.md`（運動モデルの節を足した）。
    `/ekf_odom` は v_xy・omega_yaw のまま（v_z などは base 座標の twist と合わないので出さない。ユーザーが選んだ）。
  - **v_z・omega_roll・omega_pitch の `Q`・`P_init` は 0**（ユーザーが選んだ）：その 3 つと P のその行・列は 0 のままで、足す前の 8 状態と同じ動き。
    値は後で調整する。`ekf.yaml`、localization_bringup の `gazebo.yaml`・`blue.yaml`（`Q` を上書きしている 2 つ）を 11 要素にした。
  - テスト：運動モデル・ヤコビアン・坂のテストを 11 状態に直し、`SlopeZFollowsVzDuringNdtOutage`（v_z の `Q` を正にすると NDT が 2 s 途切れても
    z が坂に沿って進む）を足した。
  - localization_tools：`plot/plot_runs.py`（候補ごとに 1 回ずつの値を点で並べる図）、`eval/results/results_state11.jsonl`。
- 結果：
  - テスト 40 個が通った。坂（1/12）で NDT が 2 s 途切れたあとの z の誤差は、v_z なし 0.170 m、v_z あり（`Q` 1e-2）0.050 m。
  - 同じ観測の列（再生の出力の `/ndt_pose` と元の録画の `/wheelchair/odom`、1805 回の更新）を前の 8 状態と 11 状態の `LaggedEkf` に入れると、
    x・y・z・yaw・omega は完全に一致、roll・pitch・v・P の差は 7e-18 以下（丸め誤差）。
  - `spin360_w1_ekf2` を前の 8 状態で 5 回、11 状態で 4 回再生（`tune_run.py`）。ノードは `gazebo.yaml` の 11 要素の `Q` を WARN なしで読んだ。
    yaw の跳ねは再生ごとにいくつかの値のどれかになる：回転→前進は 3.00° か 3.66°（8 状態は 5 回中 2 回、11 状態は 4 回とも 3.66°）、
    停止は 2.65・3.06・3.5° 付近（8 状態の 1 回と 11 状態の 4 回が 3.5° 付近）。定常の回転中の yaw 0.17〜0.21°、xy 46 mm は同じ程度。
    同じ観測では丸め誤差まで一致するので、差は再生ごとのばらつき（11 状態が 4 回とも同じ側になったのは偶然とみている。確かめるなら回数を増やす）。
  - 注意：`eval/batches/` の古い候補の 8 要素の `Q`・`P_init` は、WARN を出してコードの既定値になる（そのままでは使えない）。

![同じ録画の再生：8 状態（5 回）と 11 状態（4 回）の 1 回ずつの値](dev_log_images/state11_replay_runs.png)

## 2026-11-06

### 75. MATLAB の myplotResult が、点群と姿勢の新しい組が 1 つしかない記録で止まるのを直す

- 目的：実機で MATLAB（CR_debug）を動かすと、走行後の `plotter.myplotResult` が `plotPosition` の `xlim(T([1,end],:)')` で
  「Limits must be a 2-element vector of increasing numeric values」と止まった（ユーザーの報告）。
- 原因：`LIDAR_pose` の図の横軸は新しい組を作った周期の時刻なので、新しい組が 1 つしかないと範囲の両端が同じになる。
  この PC にある今日の記録（Gazebo、新しい組 180）の写しで、2 つ目以降の `LIDAR_new` を false にすると、直す前のコードで同じエラーになった。
- やったこと（whill_common_matlab の cr_debug）：横軸の範囲を決める `timeLim` を足し、点が 2 つ以上あって時刻が進むときだけ `xlim` にした（5 か所）。
- 結果：組が 1 つの記録でも、元の記録でも図が描けた。`myplotPointCloudVideo` も組が 1 つの記録で動画を作れた（369 フレーム）。
- まだのこと：実機で新しい組が 1 つしかできなかった理由は分かっていない。点群の stamp の時刻の TF が引けないと前の組のままになる（`LIDAR_waiting`）ので、
  ラズパイと自己位置推定の PC の時計のずれなどが考えられる。実機の記録（`data/<日付>/<時刻>`）で `LIDAR_waiting` と点群の stamp・`Now` を調べる。

## 2026-11-07

### 76. ekf_localizer の v_z・omega_roll・omega_pitch の Q を調整する（実機 blue は omega 0.1、Gazebo は 0）

- 目的（ユーザー指示）：74 で足した 3 つの速度の `Q`（0 のまま）を決める。ユーザーと決めたこと：実機 blue の録画で調整して Gazebo で確かめる、
  変えるのは足した 3 つだけ（z・roll・pitch の `Q` は今のまま）。
- 指標：点群の stamp の時刻の予測値（`/tf` を補間して取付を掛けた LiDAR の姿勢。NDT の初期値・MATLAB の `LIDAR_pose` と同じ）− NDT の解の
  |z|・|roll|・|pitch|・|yaw|・水平の平均（実機に真値は無い）。Gazebo は予測値 − 真値も。`plot/plot_matlab_outputs.py` に z・roll・pitch を足した。
  録画の真値（Gazebo）・NDT の解（実機）で z・roll・pitch の動きを見ると、Gazebo は真の z の幅 0 mm・roll/pitch 0.02° 以下でほぼ動かない。
  実機 blue のその場の回転（spin5）は NDT の roll・pitch の幅が約 3°、z が 7 cm。
- やったこと：
  - localization_tools：`eval/outputs_batch.py`（候補ごとに録画全体を `replay_outputs.py` で再生し、指標を jsonl に足す。回を外側に回し、
    最初に録画を読んでおく）、`plot/plot_q_sweep.py`（Q ごとの指標）、`plot/plot_runs.py` に入れ子の指標（`prior_ndt.roll` など）。
    候補は `eval/batches/batch_qvel_*.json`、結果は `eval/results/results_qvel_{blue,blue_check,gazebo}.jsonl`。
  - 候補：v_z だけ 1e-4〜1e-1、omega_roll・omega_pitch（同じ値）だけ 1e-4〜10（`P_init` は正の Q のとき 0.01）。
  - 調整用の録画 `blue_calibration_20261016_141128` で 2 回ずつ、調整に使っていない `blue_spin5_20261016_160557` で 3 候補を 3 回ずつ、
    Gazebo `gazebo_spin5_20261016_111637` で 1 回ずつ（3 候補は 3 回）。
  - **`blue_calibration_20261016_133648`・`134316` は使えなかった**：ラズパイの時計がずれていて、受信時刻 − stamp が点群 60134 s・オドメトリ
    60136 s（点群とオドメトリの間も 1.67 s）。`stamp_mode: stamp` では NDT が点群の stamp の TF を引けない（`141128` 以降はずれていない）。
  - ホストを起動し直していたので、ユーザーが `net.core.rmem_max`・`rmem_default` を 8 MB に戻した（NDT が解いたのは 141128 で 1379〜1382、spin5 で 1515〜1516。落ちていない）。
- 結果（予測値 − NDT の解の平均。調整用の録画、2 回の平均）：

  | Q | z [mm] | roll [°] | pitch [°] | yaw [°] | 水平 [mm] |
  |---|---|---|---|---|---|
  | 0（前） | 4.02 | 0.0588 | 0.0587 | 0.0347 | 2.30 |
  | v_z 1e-3 | 4.10 | 0.0587 | 0.0599 | 0.0343 | 2.22 |
  | v_z 1e-2 | 4.18 | 0.0604 | 0.0610 | 0.0347 | 2.30 |
  | v_z 1e-1 | 4.45 | 0.0615 | 0.0608 | 0.0340 | 2.31 |
  | omega 1e-3 | 4.02 | 0.0571 | 0.0606 | 0.0330 | 2.29 |
  | omega 1e-2 | 4.07 | 0.0563 | 0.0564 | 0.0317 | 2.30 |
  | omega 1e-1 | 4.03 | **0.0543** | **0.0545** | **0.0310** | **2.19** |
  | omega 1 | 4.02 | 0.0610 | 0.0591 | 0.0320 | 2.30 |
  | omega 10 | 3.96 | 0.0924 | 0.0751 | 0.0308 | 2.55 |

  - v_z は Q を大きくするほど z が悪くなる（NDT の z の揺れを拾う）。Gazebo（1 回ずつ）の真値との差の z も 6.8〜7.5 mm で、前（7.4 mm）と変わらない。→ 0 のまま。
  - omega_roll・omega_pitch は 0.1 で最小。同じ候補の 2 回の差は約 0.001° で、差はばらつきより大きい。
  - 調整に使っていない spin5（3 回ずつ）：前 roll 0.0740・pitch 0.0783・水平 3.78 mm、omega 0.01 で 0.0724・0.0772・3.79、
    omega 0.1 で **0.0673（−9 %）・0.0747（−5 %）・3.68（−3 %）**。yaw（0.061°）と z（4.6 mm）は変わらない。
  - Gazebo（3 回ずつ）の予測値 − 真値：前 roll 0.120°・pitch 0.100°、omega 0.01 で 0.130・0.113、omega 0.1 で **0.139（+15 %）・0.117（+16 %）**
    と悪くなる（真の roll・pitch がほとんど動かないので、速度を持たせると NDT の揺れを追う）。yaw（0.19°）・水平・z は変わらない。
  - 実機の改善は真値が無いので、実際の傾きの動きを予測できたのか、NDT の時間的につながった誤差を追っただけかは区別できない。
- 決めたこと（ユーザー）：**実機 blue の `blue.yaml` を omega_roll・omega_pitch 0.1**（`P_init` 0.01。v_z は 0）、**Gazebo は 0 のまま**、
  red・white は録画で確かめるまで `ekf.yaml` の 0 のまま。`blue.yaml` だけで spin5 を再生すると（上書きなし、1 回）roll 0.0688・pitch 0.0752°、
  起動ログの `Q`・`P_init` も 11 要素で読まれていた。

![調整用の録画（実機 blue_calibration_141128）：Q ごとの予測値 − NDT の解（左 v_z、右 omega_roll・omega_pitch、灰色は Q 0）](dev_log_images/qvel_blue_ndt.png)

![調整に使っていない実機 blue_spin5：予測値 − NDT の解（1 回ずつの値）](dev_log_images/qvel_blue_spin5_check.png)

![Gazebo gazebo_spin5：予測値 − 真値（1 回ずつの値）](dev_log_images/qvel_gazebo_check.png)


### 77. 取付の rpy を rad で表示、走ってよい範囲の確認をやめる、走り出しを Enter に

- 目的（ユーザー指示）：(1) パラメータ推定の取付の roll・pitch・yaw の表示を、設定（env の `static_tfs` の `rpy`）と同じ rad にする。
  (2) テスト走行・パラメータ推定の走行で、走ってよい範囲の確認をやめる。(3) 実機の走り出しの確認を `yes` から Enter にする。
- やったこと（localization_tools）：
  - `calibrate.py` の summary、`calibrate_mount_scale.py` の取付の yaw（区間ごと・最終）と roll・pitch の表示、図 `mount_scale_yaw.png` の縦軸を rad にした
    （`summary.yaml` はもとから rad）。RANSAC のしきい値 `ransac_threshold_deg`、NDT の yaw の変化、旋回の角度、ノイズの表の roll・pitch・yaw は deg のまま。
  - `drive_test.py`：走る前の軌跡が範囲に収まるかの確認と、走行中の範囲の外に出たら止める処理を消した。走る前の計画（軌跡の前・左の幅）は表示する。
    設定（`drive/config/*.yaml`）の `area`・`plan_margin` を消した（`plot_drive_paths.py` は `area` があれば重ねる）。止めるのは、姿勢が 0.5 s 来ない・
    ジョイスティック・時計の停止・区間 60 s・Ctrl-C。
  - 確認（`confirm: true`、実機）は Enter で走り出す。何か入力して Enter なら取りやめ。
  - localizer_docker の README・`src/aliases.txt` の `drive_list`・`calibration_plan` の説明から「範囲に収まるか」を消した。
- 確かめたこと：
  - 実機 blue の録画 `blue_calibration_20261016_141128` で `calibrate` を動かすと、取付は roll −0.013811・pitch +0.016072・yaw +0.019088 rad
    （`blue.yaml` の `static_tfs` は −0.0138・0.0167・0.0191）。
  - `calibration_plan blue`・`drive_test.py red spin5 --simulate` は範囲の判定なしで計画を表示し、終了コード 0。
  - Gazebo で `confirm: true` の設定と止まるだけの動きで、`x` + Enter は取りやめ（終了コード 1）、Enter だけなら走り出して最後まで動いた（終了コード 0）。

![実機 blue_calibration_141128：直進の区間の各時刻の取付の yaw と最終値（rad）](dev_log_images/mount_scale_yaw_rad_blue_141128.png)

## 2026-11-09

### 78. 実機の 2 つの記録（2026-11-07）の点群地図の動画を作り直す

- 目的（ユーザー指示）：実機の記録 `20261107_214852_manual_control`・`20261107_220334_testRun`（外付け SSD の `whill_common_matlab-cr_debug/data/20261107/`）の動画を、
  `main.m` が参照している点群地図 `soken_20261106.pcd` で作り直す。
- やったこと：ホストの MATLAB R2026a（`-batch`）で、SSD の `whill_common_matlab-cr_debug` の `plotter.myplotPointCloudVideo(<記録>, <地図>)` を実行した。`main.m` の `mapFile` の絶対パス
  （`/home/student/Desktop/...`）はこの PC に無いので、SSD の同じフォルダの直下にある同じ名前の pcd を渡した。コードは変えていない。前の動画は `pointcloud_map_old.avi` に改名して残した。
- 結果：各記録の `result/video/pointcloud_map.avi`（1200×760、20 fps、Motion JPEG）。

| 記録 | 長さ | フレーム数 | 作成時間 |
|---|---|---|---|
| `20261107_214852_manual_control` | 53.15 s | 1063 | 72 s |
| `20261107_220334_testRun` | 18.40 s | 368 | 22 s |

- 前の動画と比べると（`manual_control` の中ほどの 1 フレーム）、長さ・時刻・地図と点群の形は同じだが、前の動画は図が拡大されていて軸ラベルが切れ、凡例が地図に大きく重なっていた。
  作り直した動画は図全体が収まっている。前の動画がそうなった原因は調べていない。

![manual_control の動画（t = 47.88 s）](dev_log_images/pointcloud_video_manual_control_20261107.png)

![testRun の動画（t = 16.58 s）](dev_log_images/pointcloud_video_testRun_20261107.png)

### 79. 使っていないノード・トピックの廃止と、MATLAB の sensor(8) を sensor(5) にまとめる

- 目的（ユーザー指示）：使っていない `/tf_rviz`・`/wheelchair/accel`・`cloud_stamp_corrector` と `/localization/points`・ekf_localizer の点群の購読・MATLAB の CR_debug の `/ekf_pose` の購読をやめる。
  sensor(8) を廃止して sensor(5) に後輪間中心と LiDAR の位置をまとめる。点群は可能な限り最新を使う。
- やったこと：
  - **時刻**（ユーザー指示：点群のトピックの stamp は変えず、EKF の計算にだけ使う）：`stamp_mode` は残した。launch が NDT の `scan_time_source`（`stamp` → `message`、`receipt`・`auto` は同じ名前）と
    `odom_covariance` の `stamp_mode` に入れる。NDT は受信した時刻を `/ndt_pose` の stamp と TF の初期値を引く時刻に使い、`/velodyne_points` はそのまま。NDT に `auto`（`scan_time_auto_threshold`、launch が `clock_offset_threshold` を入れる）を足した。
  - lidar_localization：`/tf_rviz`（`publish_rviz_tf`）と `cloud_stamp_corrector` を消した。単体の launch の RViz の `/tf` の付け替えも消した。
  - whill_odometry：`/wheelchair/accel` と、加速度だけに使っていた `accel_time_constant`・`input_timeout` を消した。
  - ekf_localizer：点群の購読・`time_source`・`points_topic` を消した。観測の時刻は常にメッセージの stamp（`measurementTime`）。
  - localization_bringup：`nodes.cloud_stamp_corrector`（残っていると launch がエラー）と環境ファイルの該当行を消した。`node_graph.md` の `/path` の購読者（RViz には表示が無い）と `/ekf_pose` の説明も今に合わせた。
  - MATLAB（`cr_debug`）：sensor(8) を廃止。`sensor(5) = true` で `Plant`（最新の map → base）と `data.LIDAR_pose`（点群の stamp の map → velodyne）が入る（時刻は今まで通り）。新しい点群の stamp の TF が引けないときと、
    |今の時刻 − 点群の stamp| が `lidarStampThreshold`（既定 0.1 s。`cfg.lidarStampThreshold`）以上のときは、前の組を使わず最新の TF で組にする（`data.LIDAR_latest_tf`）。TF が 1 つも無いときだけ前の組のまま（`LIDAR_waiting`）。
    実機の `/ekf_pose` の購読をやめ、CR_debug の実機で sensor(4) を true にするとエラーにした。`LiDAR_pair_interval` の図は点群の stamp で描く（最新の TF の組では `LIDAR_pose.Stamp` が点群の stamp と違うため）。
- 結果：
  - ekf_localizer のテスト 40 個は通った。実機 blue の launch で `/tf_rviz`・`/wheelchair/accel`・`/localization/points` は無く、NDT の `scan_time_source` は `message`。
  - Gazebo の `test_spin` を再生して MATLAB（`replay_matlab.sh`）：1333 周期で新しい組 486、最新の TF で組にしたもの 1、TF が無かった周期 18（推定の開始前）。図・動画は作れた。
    `lidarStampThreshold` を 0.001 s にした確認では、新しい組 190 のうち 182 が最新の TF の組になった（`LIDAR_pose.Stamp` と点群の stamp の差は最大 0.101 s）。
  - `stamp_mode` ごとの再生（`spin360_w1_ekf2`、各 1 回、NDT 192 回）：定常の yaw 誤差は `stamp` 0.224°・`receipt` 0.241°・`auto` 0.169°、xy 0.047・0.046・0.046 m（1 回ずつなので差はばらつきの範囲）。
    `auto` で受信した時刻に切り替わることは無かった。
- 過去の候補ファイル（`eval/batches/` の `time_source` を書いたもの）は残した。今は `time_source` のパラメータが無いので、`receipt` の候補を流しても stamp で動く。

![Gazebo test_spin：新しい組の間隔（点群の stamp の差）](dev_log_images/matlab_sensor5_LiDAR_pair_interval.png)

![Gazebo test_spin：後輪間中心と点群の stamp の LiDAR の軌跡](dev_log_images/matlab_sensor5_Trajectory.png)

### 80. オドメトリの観測ノイズの計算を ekf_localizer に移す

- 目的（ユーザー指示）：オドメトリの共分散の計算を `odom_covariance` ノードから ekf_localizer に移す。値は実機 blue の共分散の設定を使う。
- やったこと：
  - ekf_localizer：`R_odom`・`odom_noise_alpha`・`accel_noise_tau` をパラメータにして、`OdomNoise`（`odom_model`）が R を計算する（式は今までと同じ。加速度は直前のメッセージとの差）。
    `odom_covariance_source` をやめ、メッセージの共分散は使わない。`R_odom` が正でないときは WARN を出して既定値。テストを 3 個足した。
  - `ekf.yaml` の値は blue の `R_odom` [6.08e-3, 9.92e-4]・alpha 0・tau 0。**ユーザー指示で全環境で同じ値**（Gazebo・red・white は [2.5e-3, 5.0e-3] から変わる）。倍率 `odom_scale`・Q は変えていない。
  - `odom_covariance`：倍率（`odom_scale`）と時刻（`stamp_mode`）だけのノードにした（ユーザー指示で残す。名前もそのまま）。環境ファイルから R の項目を消し、`parameters.odom_covariance` に残っていると launch がエラーで止まる。
  - localization_tools：`calibrate.py`・`calibrate_noise.py` の候補の `R_odom` を `ekf_localizer` の節に移した。過去の候補 17 個（`eval/batches/`）の R の項目も `ekf_localizer` に移した（`R_odom_other` は消した）。
- 結果：
  - ekf_localizer のテスト 43 個は通った（テストの模擬オドメトリのノイズに合わせて、テストの `R_odom` は旧既定の値を明示した）。blue・Gazebo の launch のログで `R_odom` [0.00608, 0.000992]・`odom_scale` はそれぞれの環境の値。古い項目を残した環境ファイルは launch が止める。
  - Gazebo の `spin360_w1_ekf2` を各 4 回再生（`eval/batches/batch_odom_r_ekf.json`、`eval/results/results_odom_r_ekf.jsonl`、`plot/plot_runs.py`）。平均（旧 R → blue の R）：
    NDT の angle_diff 0.189 → 0.270°（範囲が重ならない）、回転開始の yaw の跳ね 0.81 → 1.06°、定常の回転中の yaw 0.187 → 0.201°、xy 0.046 → 0.047 m（ばらつきの範囲）。
    **Gazebo では blue の R のほうが少し悪い**（R_omega が 5 分の 1 で、オドメトリの omega をより強く信じるため。Gazebo の値はもともと Gazebo に合わせて調整したもの）。
  - `alpha`・`tau` を 0 以外にした再生（`odomr_tau_check`）も最後まで動いた。blue の録画の再生と実車では確かめていない（blue の R の値は今までと同じ）。

![Gazebo の再生：オドメトリの R（旧の値と blue の値）](dev_log_images/odom_r_ekf_runs.png)

### 81. whill_odometry の `var_v`・`var_omega` の廃止

- 目的（ユーザー指示）：オドメトリの R を ekf_localizer が計算するようになり（80）、どこからも読まれなくなった `var_v`・`var_omega` をやめる。
- やったこと：whill_odometry のパラメータと、`/wheelchair/odom` の `twist.covariance` を埋める処理を消した（Gazebo の `/wheelchair/odom` と同じく共分散 0。`pose.covariance` はそのまま）。
- 結果：ビルドは通った。`motor_speed` に右 −3.6・左 1.8 km/h を入れると v 0.75 m/s・omega 1.0101 rad/s（式どおり）、`twist.covariance` はすべて 0、`var_v`・`var_omega` のパラメータは無い。実機では確かめていない。

### 82. ekf_localizer の Q・P_init・R_ndt の既定を実機 blue の値にする

- 目的（ユーザー指示）：Q・R・P の既定を今の blue の値にする。
- やったこと：`ekf.yaml`・コードの既定（`declare_parameter`・`EkfCore::Params`・`NdtModel::Params`）・README を blue の値にした。
  Q [0.05, 0.05, 0.005, 0.05, 0.05, 0.05, 0.05, 0, 0.1, 0.1, 10]、P_init [0.2, 0.2, 0.2, 0.01, 0.01, 0.01, 0.01, 0, 0.01, 0.01, 0.01]、R_ndt [2.08e-4, 1.55e-4, 9.61e-5, 5.89e-5, 6.32e-5, 1.23e-5]（R_odom は 80 で済み）。環境ファイルは変えていない。
- 環境への影響：red・white は上書きが無いので Q・P_init・R_ndt とも blue の値になった。Gazebo は `gazebo.yaml` の Q のまま、P_init・R_ndt が blue の値になった。blue は今までと同じ。
- 結果：
  - ekf_localizer のテスト 43 個は通った。4 つの環境の起動ログで値を確かめた。
  - Gazebo の `spin360_w1_ekf2` を各 4 回再生（`eval/batches/batch_qrp_default.json`、`eval/results/results_qrp_default.jsonl`）。平均（変更前 → 変更後）：
    定常の回転中の yaw 誤差 0.20 → 0.90°、NDT の angle_diff 0.22 → 1.33°、xy 誤差 0.046 → 0.058 m、回転開始の yaw の跳ね 1.27 → 2.05°、NDT が解いた回数 192 → 182（165〜190）。範囲が重ならない指標が多い。
    **Gazebo は blue の R_ndt で明らかに悪くなる**（R_ndt が約 50〜500 分の 1 になる。遅れて届く NDT に飛びついて振動する 15 と同じ傾向と考えられるが、原因は切り分けていない）。red・white の録画の再生と実車では確かめていない。

![Gazebo の再生：Q・P_init・R_ndt の既定（変更前と blue の値）](dev_log_images/qrp_default_runs.png)

## 2026-11-11

### 83. 構成の見直し（名前の統一・使っていないものの整理・共通部品・反映のスクリプト）

- 目的（ユーザー指示）：扱いやすくする。名前を中身と合わせてそろえ、無駄な処理と重複をなくす。
- やったこと：
  - **NDT の `/path` をやめた**（lidar_localization。ソースでコメントアウト）。読み手がいないのに、点群ごとに姿勢を 1 つ足して軌跡全体を
    配信し、伸び続けていた（20 Hz で 10 分走ると 12000 点）。環境ファイルの `path` の行もコメントにした。
  - **`odom_covariance` → `odom_relay`**（ノード名・`scripts/odom_relay.py`・クラス `OdomRelay`・環境ファイルの `nodes.odom_relay`・`parameters.odom_relay`）。
    80 で R を ekf_localizer に移してから、倍率と時刻しか扱っていなかった。トピック名（`/wheelchair/odom`・`/localization/odom`）と `odom_scale` は変えていない。
  - **時刻の決め方の名前を `stamp_mode`（`stamp`・`receipt`・`auto`）と `stamp_auto_threshold` にそろえた**。それまでは環境ファイル `stamp_mode`・
    `clock_offset_threshold`、NDT `scan_time_source`（`stamp` は `message`）・`scan_time_auto_threshold`、`odom_covariance` `stamp_mode`・`auto_threshold` の 4 通り。
    launch は NDT と `odom_relay` に同じ名前・同じ値で渡す。古い名前（`odom_covariance`・`clock_offset_threshold`）が環境ファイルに残っていると launch がエラーで止まる。
  - 中身と合わない名前：ekf_localizer の `velocity()`・`angularVelocity()` → `vXy()`・`omegaYaw()`、whill_odometry の `w_l`・`w_r`（並進速度 [m/s]）→ `v_left`・`v_right`。
  - 使っていない関数：ekf_localizer の `EkfCore::lastDt()`・`lastDtClamped()`（とメンバ `last_dt_`・`last_dt_clamped_`）、`LaggedEkf::historyLength()`。
  - 古い記述：環境ファイル 4 つ（R を付けるという説明、blue は「red と車椅子だけが違う」「未校正」、`gazebo.yaml` の R_ndt の値と `noise/ndt_init_noise.py`）、
    `joint_state_odometry.py`、ekf_localizer の README・`ekf_flow.md`（「`ekf.yaml` の既定は速度 3 つの Q が 0」など）、bringup の README・`node_graph.md`・`package.xml` の依存。
  - **localization_tools の共通部品を `common/` にまとめた**：`bag_io.py`（`read_bag`・`phases_of` 5 か所・stamp の変換 7 か所・`/tf_static` からの取付 3 か所）、
    `plot_style.py`（`plot_spin.py` と `calibration/plot_noise.py` にあった色・書式・`box_on`、`setup`・`style` 5〜7 か所）、`pose_math.py`（`eval/` から移し、`wrap` 3 か所）、
    `gazebo_model.py`（Gazebo の車輪の半径と間隔・倍率・URDF の取付 4〜5 か所）。再生は `tune_run.launch_and_play` の 1 つにし、`replay_outputs.py` が
    `tune_run` のモジュール変数を書き換えて流用していたのをやめた。`rerender_results.sh` は `OUT`・`T0` で出力先とツールの場所を変えられるようにした。
  - **反映のスクリプト `deploy.sh`**（作業場所）：`docker cp`・chown・`colcon build` と `sync.sh push` を 1 コマンドに（`--test`・`--mirror`）。
  - CLAUDE.md を今の仕様と規則だけにした（72 kB → 33 kB。経緯はこの開発ログの番号で参照）。
- 結果：
  - 4 パッケージのビルドと ekf_localizer のテスト 43 個は通った。
  - **ツールの出力は変わらない**：`plot/rerender_results.sh` を変更前・変更後のツールで別の場所に流し、図など 92 ファイルがバイト単位で一致。
    描き直しに入っていない 17 のスクリプト（`plot_axes.py`・`plot_matlab_outputs.py`・`evaluate_bag.py`・`compare_run.py eval`・`make_window_bag.py` など）も、
    ログの時刻を除いて出力が同じ（`plot_odom_sources.py`・`plot_velocity.py`・`compare_odom_timing.py` は変更前から、録画が無いかトピックが無くて止まる）。
  - 起動ログで、NDT と `odom_relay` に `stamp_mode`・`stamp_auto_threshold` が同じ値で入ることを確かめた（`stamp`、`auto` 0.05 s とも）。
  - 再生（今の構成）：
    - 実機 blue の `blue_spin5` 全体：NDT が解いた回数 1512（76 の同じ設定 1516）、点群の時刻の予測値 − NDT の解の xy 3.76 mm（同 3.80 mm）。
    - Gazebo の `gazebo_spin5` 全体：予測値 − NDT の解の xy 10.9・8.5 mm（76 の記録 3.0〜3.6 mm）。**82 より前の R_ndt・P_init に戻すと 3.2 mm で、
      差は 82 の既定の変更によるもの**（今回の変更ではない）。
    - Gazebo の `spin360_w1_ekf2` を同じ設定（今の既定）で 4 回再生し、82 の 4 回（`qrpdef_blue_*`）と比べた（`eval/batches/batch_rename_check.json`、
      `eval/results/results_rename_check.jsonl`。82 の 4 行も同じファイルに写した）。平均（82 → 今回）：定常の回転中の yaw 誤差 0.90 → 0.82°、
      angle_diff 1.33 → 1.23°、xy 誤差 0.058 → 0.056 m、回転開始の跳ね 2.05 → 1.77°、回転 → 前進 2.96 → 3.12°。1 回ごとの値の範囲はどの指標も重なり、
      **再生ごとのばらつきの中で同じ**（スコア 0.95、1 回ごとに 0.72〜1.09）。

![Gazebo の再生：構成の見直しの前（82）と後、同じ設定で 4 回ずつ](dev_log_images/rename_check_runs.png)

### 84. パラメータを localization_bringup の環境ごとのフォルダにまとめ、odom_relay を ekf_localizer に移す

- 目的（ユーザー指示）：設定の置き場所を 1 つにし、コードを単純にする。bringup から `env:=<色>` で起動したら `param/<色>/` の yaml を読み、
  env を付けない起動・yaml の無いノード・書いていない項目は、各ノードのコードの既定値にする。
- やったこと：
  - **localization_bringup**：環境を `param/<env>/` のフォルダにした（`env.yaml`：`use_sim_time`・起動するノード `nodes`（true / false）・`static_tfs`、
    `<ノード名>.yaml`：`ekf_localizer`・`pcl_localization`・`whill_odometry` の普通の ROS のパラメータファイル）。各 yaml には全項目を書いた
    （値は変更前に `ros2 param dump` で書き出した各環境の実際の値）。launch が入れるのは `use_sim_time`、NDT の `publish_tf`・`use_tf_init_guess`、
    `map_path`（引数を付けたとき）だけ。env を付けないと NDT と EKF だけをコードの既定値で起動する（それまでは red）。
    env の `topics`（全ノードのトピックの付け替え）をやめ、トピックは各ノードの名前のままでつなぐ。付け替えるのは ekf_localizer の `odom` → `/wheelchair/odom` と、
    NDT の `pcl_pose` → `/current_pose`（RViz と、研究室の MATLAB（whill_common_matlab の CR）の実機モードが購読する名前なので残した）だけ。
    `odom_relay`（倍率と時刻だけ）と `joint_state_odometry`（Gazebo の移動平均の代わりに試したノード。使っていなかった）を消した。
  - **ekf_localizer**：オドメトリの倍率 `odom_scale` と時刻の決め方 `odom_stamp_mode`（`stamp`・`receipt`・`auto`。receipt は EKF が受け取った時刻、
    auto は |受け取った時刻 − stamp| が `odom_stamp_auto_threshold` 以上なら受け取った時刻）を足した。NDT の観測は `/ndt_pose` の stamp のまま
    （`/ndt_pose` の受信時刻は NDT の計算の遅れを含み、20 で大きく悪化したので、点群の受信時刻は NDT 側の `stamp_mode` で入れる。ユーザー指示）。
    トピックのパラメータ `ndt_pose_topic`・`odom_topic`・`initialpose_topic` をやめた（remap と同じことをしていた）。`param/ekf.yaml` を消し、
    コードの既定値を消した yaml の値に合わせた（`use_odom` false → true、`gate_ndt` 16.81 → 1e5、`gate_odom` 9.21 → 1e5。観測モデルの構造体の
    既定（χ² の値）はテストで使うので残した）。
  - **lidar_localization**：`param/localization.yaml` を消し、コードの既定値を合わせた（`registration_method` NDT → NDT_OMP、`score_threshold` 2.0 → 0.2、
    `voxel_leaf_size`・`map_viz_leaf_size` 0.2 → 0.1、`scan_min_range` 1.0 → 0.1、`scan_period` 0.1 → 0.05、`use_pcd_map`・`set_initial_pose`・`enable_debug_topic` → true、
    `map_path` → 空、`stamp_mode` receipt → stamp、`pose_output_frame` base_link → lidar。初期姿勢は原点・回転なしのまま。消した yaml の `initial_pose_qz: 3.14`・`qw: 1.0`
    は正規化されていなかった）。単体の launch も yaml を読まない。
  - **whill_odometry**：`param/odometry.yaml` を消し、`use_stamped_input` の既定を true に。単体の launch は `input_topic_name` を引数で渡す。
  - localization_tools：環境を読む・写して書き換える `common/env_files.py` を作り、`tune_run.py`・`replay_outputs.py`・`calibrate.py`・`calibrate_ndt_noise.py` を付け替えた。
    候補の JSON に `odom_relay` など無いノードがあるとエラーにする（黙って効かないのを防ぐ）。録画するトピックから `/localization/odom` を外した。
  - docker：`ekf_params`・`lclz_params`・`odom_params [色]` は `param/<色>/` の yaml を開く。`deploy.sh --mirror` はそのパッケージの build・install も消す。
- 結果：
  - **パラメータは変わらない**：変更前後に、4 つの環境で全ノードのパラメータを `ros2 param dump` で書き出して比べた。違うのは、消したトピックのパラメータ、
    ekf_localizer に移った `odom_scale`・`odom_stamp_mode`・`odom_stamp_auto_threshold`（odom_relay の値と同じ）、whill_odometry の `input_topic_name`
    （remap していた中の名前 → 実際の名前）だけ。env なしは red の値からコードの既定値に変わった（意図どおり）。
  - トピックのつながりを `ros2 node info` で確かめた（blue・gazebo・env なし）。ekf_localizer は `/wheelchair/odom` を購読し、`/localization/odom` は無くなった。
  - ekf_localizer のテスト 43 個は通った。
  - Gazebo の `spin360_w1_ekf2` を 4 回再生し、83 の 4 回と比べた（`eval/batches/batch_structure_check.json`、`eval/results/results_structure_check.jsonl`）。
    1 回ごとの値の範囲はどの指標も重なり、ばらつきの中で同じ（スコア 0.87、1 回ごとに 0.73〜0.96。83 は 0.76〜1.15）。
  - 実機 blue の `blue_spin5` 全体の再生：NDT が解いた回数 1511（83 は 1512）、予測値 − NDT の解の xy 3.65 mm（83 は 3.76 mm）。
  - `odom_stamp_mode: auto`（閾値 0.05 s）と NDT の `stamp_mode: auto`：再生の最初の 2 個だけ受け取った時刻を使い（ずれ 80〜83 ms）、あとは stamp。
  - 推定（`calibrate.py`）は Gazebo の `gazebo_calibration` で R・倍率・取付が 10-16 の結果と一致。実機 blue でも倍率 [1.014, 1.0141]・車輪の間隔 0.495 m を
    新しいフォルダから読んだ。NDT の R（`calibrate_ndt_noise.py`）は NDT を動かし直すので末尾の桁だけ違う（x 0.000735 → 0.000733 など）。
  - イメージを再ビルドして `test` を作り直した。

![Gazebo の再生：パラメータを bringup にまとめる前（83）と後、同じ設定で 4 回ずつ](dev_log_images/structure_check_runs.png)

## 2026-11-12

### 85. SLAM（lidarslam）を自己位置推定に組み込む

- 目的（ユーザー指示）：NDT の代わりに SLAM（lidarslam_ros2）で EKF と動かせるようにする。コマンド `lidarslam` で起動し、パラメータは NDT のときと
  同じ環境のフォルダ（`param/<env>/`）に `lidarslam.yaml` を足す。SLAM の各周期の初期値は NDT と同じく TF（EKF の予測値）から取り、SLAM は TF を出さない。
  SLAM のプログラムの変更は最小限にし、savemap など今の機能は残す。出力の型は NDT と同じにする。EKF を起動しないときは、launch 側の単純なノードが
  NDT・SLAM の解から取付で TF map → base を出す。
- やったこと：
  - **lidarslam_ros2** を `src/` に置いた（`repos.yaml`、`clone_repos.sh` は `--recursive`。`deploy.sh` は 1 つのリポジトリの複数のパッケージに対応）。
    **scan_matcher** に足したのは 2 つだけ（36 行）。
    - `use_tf_init_guess`・`tf_init_guess_timeout`（NDT と同じ名前・既定値 false・0.05 s）：点群の stamp の `global_frame_id` → `robot_frame_id` を TF から引いて
      初期値にする。引けなければ前回の解。
    - `/slam_pose`：NDT の `/ndt_pose` と同じ型・QoS（PoseWithCovarianceStamped、reliable、深さ 10、共分散 0、stamp は点群の時刻）。
      もとの `/current_pose`（PoseStamped。研究室の MATLAB CR の sensor 4 の型）はそのまま。
    - 既定値は今までと同じ動きなので、パッケージ単体の launch（`ros2 launch lidarslam lidarslam.launch.py`、パッケージの `lidarslam.yaml`）はそのまま使える。
    - graph_based_slam は変えていない。
  - **localization_bringup**：
    - `localization.launch.py` に `matcher`（`ndt`・`lidarslam`）を足した。lidarslam のときは pcl_localization の代わりに scan_matcher（`input_cloud` → `/velodyne_points`）と
      graph_based_slam を起動し、EKF の `ndt_pose` を `/slam_pose` に付け替える。RViz は lidarslam の `mapping.rviz`。
    - `lidarslam.launch.py`：`matcher:=lidarslam` で `localization.launch.py` を読むだけ（引数は `env`・`use_ekf`・`rviz`）。
    - `param/<env>/lidarslam.yaml`（4 つ）：scan_matcher と graph_based_slam の全項目。位置合わせ・地図・ループの値はパッケージの `lidarslam.yaml` と同じ。
      `robot_frame_id: velodyne`（解が NDT と同じ LiDAR の姿勢になり、点群を変換しない）。初期姿勢は `pcl_localization.yaml` と同じ値。
    - TF：NDT・scan_matcher には launch がいつも `publish_tf: false`、`use_tf_init_guess` = EKF を起動するか、を入れる。
      **EKF を起動しないときは `pose_to_tf`**（`scripts/pose_to_tf.py`、約 60 行）が `/ndt_pose` か `/slam_pose` を購読し、取付 base → LiDAR（TF）の逆を掛けて
      map → base を解の stamp で出す（フレームの名前は `ekf_localizer.yaml` の値）。それまでは NDT が自分で出していた（NDT のコードは変えていない）。
  - docker：`lidarslam [red|blue|white|gazebo]`（既定 red）で `lidarslam.launch.py` を起動、`slam_params [色]` は `param/<色>/lidarslam.yaml` を開く。`savemap` は同じ。
  - localization_tools：録るトピックに `/slam_pose` を足し、`tune_run.py` は `matcher:=lidarslam` で SLAM の指標（EKF なしは `/slam_pose`）、
    `replay_outputs.py` は `LAUNCH_ARGS` で launch の引数を足せるようにした。angle_diff（NDT の `/localization_debug`）が無いときは NaN。
    図は `plot/plot_slam_compare.py`。
- 結果：
  - **NDT のときのパラメータは変わらない**：変更前と後の launch で、gazebo・blue・env なし・blue の EKF なしの全ノードを `ros2 param dump` で比べた。
    違うのは EKF なしの NDT の `publish_tf`（true → false。TF は pose_to_tf）だけ。Gazebo の NDT＋EKF の再生も 84 の範囲（xy 平均 57 mm）。
  - **SLAM のつながり**：EKF は `/slam_pose` と `/wheelchair/odom` を購読し、scan_matcher は `/velodyne_points` を購読。`/tf` に流れたのは EKF（か pose_to_tf）の
    map → base だけ（scan_matcher・graph_based_slam は TF の publisher を作るが出さない）。TF の初期値が引けなかったのは、EKF が初期化する前の始めの 1 回だけ。
  - **pose_to_tf**：EKF なしの再生（NDT・SLAM）で、`/tf` の map → base_footprint は解·取付⁻¹ と全部（303・309 個）一致（差 0.0001 mm 以下）。
  - **Gazebo**（`spin360_w1_ekf2`、SLAM＋EKF を 3 回）：3 回ともほぼ同じ値。真値との差は、再生の始め（動く前）から xy 68 mm・yaw −1.9° のずれがあり、
    動いている間の yaw の変化は小さい（標準偏差 0.34°。NDT＋EKF は 0.96°。NDT＋EKF は回転中に ±1.5° ほど振動している（82 の小さい R_ndt））。
    xy は直進で 228 mm まで増える。SLAM の地図の座標は初期姿勢で決まり、`initial_pose`（Gazebo の出現位置から計算した値）とこの録画の再生開始時の
    姿勢がずれているため（yaw 1.9° のずれは原点から 3 m で約 100 mm）。NDT は既存の地図に合わせるのでこのずれは出ない。
  - **実機 blue**（`blue_spin5` 全体、14.6 m）：`/slam_pose` 1522 個（NDT は 1508 個）。SLAM と NDT の地図の座標は違う（NDT の地図は LiDAR の高さが z = 0）ので、
    どちらも最初の姿勢からの相対で比べると、SLAM − NDT は最後に xy 5 mm・yaw 0.04°、最大で xy 32.5 mm・yaw 0.69°。
  - **savemap**：SLAM の再生中に `/map_save` を呼ぶと、launch の作業ディレクトリに `map.pcd`（345 kB）が書かれた。`pose_graph.g2o` は 0 バイトだった
    （graph_based_slam は変えていない。この短い録画の部分地図が少ないためかは未確認）。
  - **パッケージ単体**：パッケージの `lidarslam.yaml` で scan_matcher を起動すると、今までどおり `publish_tf: true`・`use_tf_init_guess: false` で `/tf` と `/current_pose` を出した。
- 未確認・注意：
  - graph_based_slam で直した姿勢は scan_matcher と EKF には戻らない（直るのは保存する地図だけ）。
  - EKF の `R_ndt` は NDT と同じ値。SLAM の解の誤差の大きさに合わせた調整はしていない。
  - SLAM の時刻は点群の stamp だけ（NDT の `stamp_mode` に当たるものは無い）。
  - `/initialpose`（RViz の 2D Pose Estimate）は scan_matcher に届かない（購読するのは PoseStamped の `/initial_pose`）。
  - 実機での走行（再生でない）、`lidarslam` コマンドからの RViz の表示は確かめていない。

![Gazebo の再生：NDT＋EKF と SLAM（lidarslam）＋EKF、SLAM 単体の真値との差](dev_log_images/slam_vs_ndt_gazebo.png)

### 86. md とプログラムの食い違いを直す

- 目的（ユーザー指示）：各リポジトリの md（README・docs・CLAUDE.md）をプログラムと突き合わせ、違う所をすべて直す。プログラムは変えない。
- やったこと（md だけ）：
  - ekf_localizer：README の「トピック名はパラメータで変えられる」（2026-11-11 にやめた）を remap だけに、`tf_future_steps` の行に環境の値（2・1）を足した。
    `docs/ekf_flow.md`：`gate_ndt` の既定（ノードは 1.0e5。16.81 は観測モデルの構造体の既定）、実機の時刻の表（今は点群・オドメトリとも stamp）、
    反転の遅れ（約 0.1 s は移動平均 0.2 s だった 2026-10-12 までの値）、クラス図（`observationJacobian` → `lidarPoseJacobian`、`at`・`OdomNoise` を足した）。
  - lidar_localization：README の IO がフォーク元のままだった（`/cloud` → `/velodyne_points`、`/initialpose`・`/pcl_pose` の型、初期値の TF のフレーム、
    `/localization_debug`）。demo の launch は自分で `localization2.rviz` の RViz と取付の静的 TF を出す。
  - localization_bringup：`gazebo.yaml`（今は `param/gazebo/`）、launch が入れる値（`publish_tf`・`use_tf_init_guess`）は yaml に書かなくてよいこと。
  - localization_tools：`calibrate.py` は `calibrate_ndt_noise.py` を呼ばない（README の中で矛盾していた）、`common/env_files.py`・`eval/` の全スクリプト、
    `LAUNCH_ARGS`（lidarslam の再生）と `plot/plot_slam_compare.py` を足した。
  - 作業場所の README：`deploy.sh` がビルドするのは 4 つではなく 5 つのリポジトリ。docker の README：コマンド `scanmatch_cli` を足した。
  - CLAUDE.md：`calibrate.py` は R_ndt をどの target でも出す（Gazebo だけなのは `--truth`）、コードの既定と環境で違う値（`tf_future_steps`・`tf_past_steps`・
    `odom_scale` など）、`savemap` の重複。
- 結果：md だけの変更なので、推定の動作・数値は変わらない。docker の README を変えたので、イメージを再ビルドして `test` を作り直した。
- 気づいたこと（直していない。プログラムの値）：
  - `drive/config/blue.yaml` の `feedback.mount`（走行中の監視で `/ekf_pose` を車体に直す取付）が red と同じ値（x −0.17、yaw 0.017）で、
    blue の `env.yaml` の取付（x −0.195、rpy −0.0138・0.0167・0.0191）と違う。
  - lidar_localization の単体の launch の取付の yaw は −0.017 rad で、red・white の `env.yaml` は +0.017 rad。
  - 2 つともユーザーの判断でそのままにする。

### 87. calibration が Gazebo で動くか確かめる

- 目的（ユーザー指示）：パラメータ推定（`calibration/run_calibration.sh`）が今の構成（`param/<env>/`、86 までの変更）で最後まで動くか、Gazebo で試す。
- やったこと：止まっていた Gazebo のコンテナ `20261002` を `docker start` し、ホストから `calibration/run_calibration.sh gazebo` を実行した
  （Gazebo の起動し直し → 推定器の起動・録画 → 推定用の動き → `calibrate.py`）。録画は `gazebo_calibration_20261112_181428`。
- 結果：エラーなく最後まで動いた。走行は計画どおり（左 4 周：各 17.4〜17.5 s・360.1〜360.2°・ずれ 0.03 m、直進 7.97 m）。推定は真値・URDF とよく合った。

  | 項目 | 推定 | 今の設定 | 真値・URDF |
  |---|---|---|---|
  | omega の倍率 | 0.9240 | 0.922 | 0.9240 |
  | v の倍率 | 0.9992 | 1.0 | 0.9999 |
  | 取付 x / y | −0.1711 / −0.0011 m | −0.17 / 0 m | −0.17 / 0 m |
  | 取付 roll / pitch / yaw | −0.0023 / 0.0006 / 0.00005 rad | 0 | 0 |
  | R_odom | [1.19e-8, 1.68e-7] | [6.08e-3, 9.92e-4] | — |
  | R_ndt | [3.0e-6, 2.3e-6, 4.5e-6, 7.5e-7, 6.5e-7, 4.6e-6] | blue の値 | — |

  - Gazebo のオドメトリはほぼノイズが無いので R_odom はとても小さく出る（直接測った omega の残差の R は 2.4e-4）。R_ndt も blue の値の 1/10〜1/50。
    小さい R は Gazebo で振動に入りやすい（13〜17・82）ので、env には入れていない。
  - 推定の後、test の推定器は止まっていた。Gazebo は起動したまま。

![calibration（Gazebo）：取付とオドメトリの倍率](dev_log_images/calibration_gazebo_20261112_mount_scale.png)

## 2026-11-13

### 88. 走行のスクリプトがツールを自分で写すのをやめる

- 目的（ユーザー指示）：localization_tools のプログラムを実行するときに、ホストのツールをコンテナへ自動で写すのをやめる。
  写していたのは `drive/run_test.sh`・`calibration/run_calibration.sh`（ホストから実行したとき。`run_calibration.sh` は自分と `run_test.sh` で 2 回）だけで、
  ほかのプログラム（`eval/`・`plot/`・`calibrate.py`・`matlab/replay_matlab.sh`）や ROS のパッケージは `deploy.sh` で写してから実行する前提だった。
- やったこと：2 つのスクリプトから `sync.sh push` を消した。ホストから実行しても動くのはコンテナの `/root/ros2_ws/localization_tools` で、
  ホストで直したら先に `deploy.sh`（か `sync.sh push`）で写す（ツールの README・CLAUDE.md にも書いた）。
- 結果：ホストから Gazebo で `run_test.sh gazebo spin check/no_autosync`、`run_calibration.sh gazebo check/no_autosync_calibration` を流し、
  どちらも写さずに最後まで動いた（calibration の推定は 87 とほぼ同じ：omega の倍率 0.9231、取付 x −0.1712・y −0.0015 m）。
- 関連（87 の後の質問への答え）：Enter の指示までの約 15 s は、`ros2` の確認 3 つ（`/ekf_pose`・`cmd_vel` の購読・録画するトピック。各 約 3.5 s）と
  録画の開始後の 3 s。Enter の後は 1 周ごとにしか表示しないので、車椅子が動かないと 60 s まで何も出ない。実機 white で動かなかった原因は未調査（その PC のログ待ち）。

### 89. 走る前の確認を drive_test.py の 1 つのノードにまとめる

- 目的（ユーザー指示）：実機で Enter の指示が出るまで約 15 s かかっていた。重なる確認をやめ、できるだけ単純にする。
- 原因：`run_test.sh` が `ros2` の CLI で 3 つ確かめていた（`/ekf_pose` の `topic echo --once`・`cmd_vel` の `topic info`・録画するトピックの `topic list`）。
  どれも新しいプロセスで相手を最初から探し、`--spin-time 3` を待ち切る（spin-time 0.5・3・6 s で 0.90・3.41・6.40 s）。spin-time を 1 s にすると
  見落とす（Gazebo で 20 回中 0.5 s 1 回・1 s 2 回・2 s 1 回・3 s 0 回）。1 つのノードで「そろうまで確かめる」と 20 回中 19 回 0.05 s、1 回 1.21 s。
  `drive_test.py` は既に自分のノードで `/ekf_pose` が届く・新しいことを確かめていた（重なり）。録画は起動から約 0.11 s で最初のメッセージを録る（5 回）。
- やったこと：
  - `run_test.sh`（実機）：`ros2` の CLI の確認 3 つを消した（同じ名前の録画が無いかだけ残す）。録画を始めた後の待ちは 3 s（Gazebo の推定なしは 5 s）→ 1 s。
  - `drive_test.py`：姿勢を待った後、同じノードで指令のトピックを受けるノード（`ros2 bag record` は数えない）を 5 s まで待ち、無ければ
    見つかった車椅子の `cmd_vel`（受けるノードがあるもの）を出して止める。録画するトピックで無いものは表示して続ける。`--command-topic` は使わなくなったので消した。
  - 確認は録画を始めた後になったので、欠けて止めたときは短い録画が残る（情報ファイルのメモに理由。消す処理は足さない）。
- 結果（開発用 PC。Gazebo の推定を動かし、whill_driver の代わりに `ros2 topic echo` で red の `cmd_vel` を購読）：
  - Enter の指示まで 1.25〜1.26 s（3 回）。それまでは約 15 s。
  - white（受けるノードなし）は「…を受けるノードが無い。見つかった車椅子の指令：/Drp5_whill_red/whill_node/cmd_vel」で止まった。何か入力して Enter で取りやめも動いた。
  - Gazebo の `run_test.sh gazebo spin` と `run_calibration.sh gazebo`（推定は 87・88 とほぼ同じ：omega の倍率 0.9231、取付 x −0.1713 m）は最後まで動いた。
  - 実機（LAN 越し、本物の whill_driver）では確かめていない。

### 90. NDT の R を「真値 + ノイズ」の初期値で求めるプログラムを消す

- 目的（ユーザー指示）：使っていない `calibration/calibrate_ndt_noise.py` を消す。
  - 49 で `calibrate.py` から外して以来、どこからも呼ばれていない。R_ndt は `calibrate_noise.py` が走行中の残差から求める。
  - 結果も使っていない（今の R_ndt は 4 つの環境とも blue の値。17 でこの方法の値を Gazebo の ekf_localizer に入れると振動に入りやすかった）。
  - 真値が要るので Gazebo だけ。止まる区間から 10 s 使う作りで、今の推定用の動き（止まるのは 5 s）には合っていない。
- やったこと：localization_tools から次を消した（プログラムは git の履歴にある）。
  - `calibration/calibrate_ndt_noise.py`、それだけが使う `plot_noise.plot_init_noise`・`params.ndt_noise_sigma`・`param/calibrate.yaml` の `ndt_noise` の節。
  - `plot/rerender_results.sh` のこのプログラムの行（`FULL=1` で計算し直す・`--from-json` で描き直す）。`results/` の前の図（`ndt_init_stops`・`*/ndt_noise`）はそのまま。
  - README・`calibrate.py`・`drive/profiles.yaml`・CLAUDE.md の説明。
- 結果：`calibrate.py gazebo gazebo_calibration_20261112_181428` は消す前と同じ値（R_odom・R_ndt・倍率 [0.9992, 0.924]・取付 x −0.1711 m など）。

### 91. テスト走行の取付を TF から引く（drive/config の mount をやめる）

- 目的（ユーザー指示）：`drive/config/blue.yaml` の取付（`feedback.mount`）が red・white と同じ値のままで、localization_bringup の `param/blue/env.yaml`
  （x −0.195、rpy [−0.0138, 0.0167, 0.0191]）と食い違っていた（x 2.5 cm・yaw 約 0.1°。走行中の区間の終わりの判断にだけ効く）。値を 2 か所に書かないよう、TF から引く。
- やったこと：
  - `drive_test.py`：`feedback` に `lidar: true` があれば、姿勢を LiDAR のものとして、取付（base -> LiDAR）を TF から引いて車体に直す。フレームは
    `param/<target>/ekf_localizer.yaml` の `base_frame_id`・`lidar_frame_id`（`calibrate.py` と同じ読み方）。走る前に 5 s まで待ち、引けなければ止める。引いた値を表示する。
  - `drive/config`：red・blue・white・real_in_gazebo の `mount` を消して `lidar: true` に。real_in_gazebo の説明の「real.yaml」（今は無い）を直した。
  - `plot/plot_drive_paths.py`：`/ekf_pose` の軌跡は録画の `/tf_static` の取付で車体に直す（設定の `mount` を読んでいた）。
- 結果：
  - `CONFIG=real_in_gazebo run_test.sh gazebo spin check/mount_tf_realflow`：「mount base_footprint -> velodyne (from TF): xyz [−0.170, 0.000, 1.138]」
    （前の設定の値と同じ）で最後まで走った（左 360.3°・右 −360.3°・前進 1.51 m）。軌跡の図も描けた（下。左が EKF、右が真値）。
  - 何も動いていない `ROS_DOMAIN_ID` で red の設定を流すと、5.8 s で「取付の TF（base_link -> velodyne）が 5 s 引けない」と止まった。Gazebo の設定（真値）も今までどおり走り出した。
  - 気づいたこと（今回の変更とは関係しない）：Gazebo の今のパラメータでは、旋回中に EKF の車体の位置が数 cm の範囲で細かく振れる
    （左 1 周の 13 s で道のりの合計 3.0〜3.4 m、2 cm を超える跳びが 36〜41 回。11-12 の `check/no_autosync`（変更前）も同じ。82 の前の録画では 0.05 m）。
    82 で Gazebo の R_ndt が blue の値（小さい）になった影響と考えられる（13〜17・82 の振動と同じ傾向）。

![実機の設定を Gazebo で走らせた軌跡（取付は TF から）](dev_log_images/drive_mount_tf_realflow.png)

### 92. localization_tools の不要なものを消し、Gazebo の録画に真値を入れない

- 目的（ユーザー指示）：localization_tools の中で使っていないもの・重なるものを消す。Gazebo の録画に真値 `/wheelchair/pose` を入れない。
- やったこと：
  - 消したスクリプト（どこからも呼ばれず、README・`rerender_results.sh` にも無い。git の履歴にある）：
    - 今は無いトピック `/localization/wheel_odom`（joint_state_odometry。2026-11-11 にやめた）を読む `plot/compare_odom_timing.py`・`plot/plot_odom_sources.py`
    - `plot/check_wheel_odom.py`、`plot/plot_axes.py`（robot_localization と比べていたころ）、`eval/summarize.py`（`aggregate.py` の古い版）、
      `eval/make_window_bag.py`（移動平均を 1 に決めた後は使っていない）、`eval/evaluate_bag.py`（`compare_run.py` と重なる）
  - 消した候補（`eval/batches/`）：今は無いパラメータ（`publish_trigger`・`time_source`）を使う 4 つ、やめた `joint_state_odometry` を env で消す 4 つ、
    ツールの動作確認だけの `batch_rename_check`・`batch_structure_check` と、その結果 2 つ（`eval/results/`）。
  - 録画：`drive/config` の gazebo・gazebo_ground・real_in_gazebo の `record_topics` から `/wheelchair/pose` を外した（走行中の姿勢には今も使う）。
    `calibrate.py` は、録画に真値があるときだけ `--truth` を付ける。
  - README・CLAUDE.md：Gazebo の録画に真値が無いこと、真値を使う評価・図に使えるのはそれより前の録画だけであること。
- 結果：
  - pyflakes で残りのスクリプトに新しい指摘は無い（前からの 2 件：`plot_noise.py` の使っていない import、`calibrate_mount_scale.py` の使っていない変数）。
  - `run_calibration.sh gazebo check/no_truth_calibration`：録画のトピックは 11 個で `/wheelchair/pose` は無い。推定は最後まで動いた
    （倍率 [1.0009, 0.924]、取付 x −0.1711・y −0.0009 m、R_odom [1.22e-8, 1.72e-7]。87・88 とほぼ同じ）。

### 93. 真値と比べる評価ツールを廃止し、推定の姿勢を /tf にする。コマンド calibrate をやめる

- 目的（ユーザー指示）：使わないツールを廃止していく。真値を録画しなくなった（92）ので、真値と比べる評価・図のツールは廃止する。
  推定の姿勢は `/ekf_pose` ではなく `/tf` の map → base を使い、`/ekf_pose` は録らない。毎回走って推定するので、録画から推定だけをするコマンド `calibrate` はやめる。
- やったこと（localization_tools。消したものは git の履歴にある）：
  - 消した評価・調整：`eval/tune_run.py`・`tune_batch.py`・`aggregate.py`・`compare_run.py`・`transition_eval.py`・`outputs_batch.py`、`eval/batches/`（36 個）・`eval/results/`（20 個）。
    再生の流れ（`launch_and_play`・ノードが落ちた回をエラーにする処理）は `eval/replay_outputs.py` に移した。
  - 消した図：`plot_spin`・`plot_runs`・`plot_ekf_compare`・`plot_motion_compare`・`plot_slam_compare`・`plot_q_sweep`・`plot_velocity`・`check_omega_slope`・
    `plot_odom_filter`・`plot_odom_r`・`plot_odom_truth`、`plot/configs/`、地面で真値と比べる走行設定 `gazebo_ground.yaml`・`profiles_velocity.yaml`（`run_test.sh` の
    `gazebo_launch_args`・`localization: false`、`drive_test.py --get` も）。
  - 真値の部分を消した：`calibrate_noise.py`・`calibrate_mount_scale.py`・`calibrate.py` の `--truth`、`bag_info.py` の「omega / 真値」、`plot_matlab_outputs.py` の `prior_truth`・`post_truth`。
  - `/tf` にした：`drive_test.py` の走行中の姿勢（実機・real_in_gazebo）は `/tf` の map → base（`feedback: {type: tf}`。1 つのメッセージの刻みのうち今の時刻以下で
    最も新しいもの。取付を掛ける処理と `quat_matrix` は要らなくなった）。`plot_drive_paths.py` は録画の `/tf`（stamp ごとに最後の値）。
    録画（drive の設定）と再生の出力から `/ekf_pose` を外した。
  - `sync.sh push` はコンテナ側の `.git` 以外を消してから写す（消したファイルが残らない）。`rerender_results.sh` は今のツールで描ける図だけにした。
  - localizer_docker：コマンド `calibrate` を消し（`8286fd2`）、イメージを作り直して `test` を作り直した。
- 結果：
  - `CONFIG=real_in_gazebo run_test.sh gazebo spin check/tf_feedback_realflow`：`/tf` の姿勢で最後まで走った（左 360.5°・右 −360.2°・前進 3.00 s）。
    前進の区間で EKF の車体の位置が横に ±4.5 cm、約 0.2〜0.4 s ごとに跳んだ（下の図の左。道のりの合計 2.26 m、正味 1.43 m）。`/tf` と `/ekf_pose` は同じ状態から出るので、
    読み方を変えたためではなく、91 と同じ Gazebo の振動（R_ndt が blue の小さい値）と考えられる。
  - `run_calibration.sh gazebo check/no_truth_tools_calibration` は最後まで動いた。11-12 の録画で推定し直すと、変更前と同じ値（倍率 [0.9992, 0.924]、取付 x −0.1711 m、
    R_odom [1.19e-8, 1.68e-7]、R_ndt も 6 つとも同じ）。
  - `replay_outputs.py`（Gazebo）の出力は `/tf`・`/tf_static`・`/ndt_pose`・`/ekf_odom`・`/localization_debug`・`/clock`、`plot_matlab_outputs.py` も描けた。
    `rerender_results.sh`（14 本）はエラーなし。pyflakes の指摘なし。
  - コンテナを作り直した後：ekf_localizer のテスト 43 個が通った。ROS 2 の通信は 127.0.0.1 の UDP だけ（TCP なし、239.255.0.1 に参加しない）。

![実機の設定を Gazebo で走らせた軌跡（/tf の map → base。左が今回、右が 91 の録画）](dev_log_images/drive_tf_feedback_realflow.png)

### 94. ekf_localizer の構造と名前を整理する（動作は変えない）。パラメータ名を 4 つ変える

- 目的（ユーザー指示）：ekf_localizer の構造・ファイル名・関数名・変数名を見直し、指摘したものをすべて直す。ROS のパラメータ名も変える。
- やったこと（ekf_localizer。計算は変えない）：
  - ファイル：組み立て（`EkfFilter`・`createFilter`）を `ekf_params` から `ekf_filter.hpp/.cpp` に分けた。角度と姿勢の変換（`normalizeAngle`・`rpyFromRotation`・
    `rotationFromRpy`、新しく `poseToVector`・`poseFromVector`・`wrapPoseAngles`）を `pose_utils.hpp/.cpp` にまとめた。
    テスト `test_ekf_models.cpp`（914 行）を `test_ekf_core`・`test_ndt_model`・`test_odom_model` と共用の `test_helpers.hpp` に分けた（gtest は 5 つ）。
  - 既定値を 1 か所に：`declareEkfParameters` は構造体（`EkfParams` と各 `Params`）の初期値から宣言する。観測モデルのゲートの既定も 1e5 にそろえ
    （それまで構造体は 16.81・9.21、パラメータは 1e5）、テストは χ² の 99% を明示する。
  - 重複をまとめた：ゲートつきの更新（連続棄却回数と d² の書き換え）を `ObservationModel::gatedUpdate` に、NDT の中心差分のヤコビアン 2 つを 1 つの関数に。
  - 名前：秒の時刻は `time`・`t`、`stamp` は ROS のメッセージの stamp だけ（`Measurement::time`、`EkfCore::time()`、`LaggedEkf::latestTime()`）。
    `EkfConfig` → `EkfParams`、`Outcome` → `ApplyResult`、`LaggedEkf::Result` → `AddResult`、`EkfFilter::lagged` → `ekf`、`kN` → `kStateSize`、
    `prm_` → `params_`、ゲートの番号 `gate_` → `gate_index_`、`gate()` → `gateState()`、ゲートの値 `gate` → `gate_threshold`、`OdomNoise::update` → `variance`、
    `publish()` → `publishPoseAndOdom()`、`tfMsg()` → `baseTransformMsg()`。
  - パラメータ名：`predict_rate` → `publish_rate`、`accel_noise_tau` → `odom_noise_tau`、`gate_ndt` → `ndt_gate`、`gate_odom` → `odom_gate`。
    古い名前を渡すと「renamed to」の WARN を出す（値は使わない）。localization_bringup の `param/<env>/ekf_localizer.yaml` 4 つと `docs/node_graph.md`、
    README・`docs/ekf_flow.md` を合わせて直した。
- 結果：
  - テスト 40 個が通り、テストが出す数値（v rms 0.0575 → 0.0332、2 s 欠測後の位置誤差 0.886 → 0.037 m など 9 行）は変更前と 1 文字も違わない。
  - 古い名前（`gate_ndt`・`predict_rate`）で起動すると WARN が 2 つ出て、既定値で動く。
  - Gazebo の `spin360_w1_ekf2` を `replay_outputs.py` で再生：yaml の値が新しい名前で入り（`odom_scale` [1, 0.922] など）、エラーなし。
    `/ekf_odom` の LiDAR の位置と同じ時刻の `/ndt_pose` の差は、変更後 xy 平均 24.9 mm・yaw 平均 0.626°、変更前のコードで同じ録画を再生して 22.4 mm・0.627°
    （再生ごとのばらつきの範囲）。
  - 図はない（動作を変えない整理のため）。

### 95. MATLAB（CR_debug）で取付 base → velodyne を rigidtform3d で受け取る

- 目的（ユーザー指示）：MATLAB で base_link → velodyne の TF を引き、estimator で使えるようにする（使い道はまだ決まっていない）。
- やったこと（whill_common_matlab の `cr_debug`）：
  - `SensorFetcher` が sensor(5) のとき毎周期 `/tf_static` から base → velodyne を引き、`sensordata.tform_velodyne`（`rigidtform3d`。velodyne の座標の点を
    base の座標に直す向きで、`pctransform` にそのまま使える）に入れる。引けなければ `[]`。base は Plant と同じで実機 `base_link`、Gazebo `base_footprint`。
    取付は変わらないが、保存して使い回すより毎周期引く方がコードが単純なのでそうした（ユーザー指示）。
  - TF を引く `lookup` の親を map に決め打ちせず、`lookup(parent, child, stamp)` にした。estimator は `Estimate2` の `result.RawData` で記録に残る。
- 結果：
  - 実機 blue の `blue_spin5_20261016_160557` を `replay_matlab.sh` で再生（1844 周期）：再生の前の 25 周期だけ `[]`、そのあとは毎周期
    `rigidtform3d` で、`param/blue/env.yaml` の取付（xyz [−0.195, 0, 1.2]、rpy [−0.0138, 0.0167, 0.0191]）との差は最大 1.0e−17。
  - Gazebo（MATLAB を後から起動）：base_footprint → velodyne は (−0.17, 0, 1.1377)、回転なし（URDF と一致）。transient_local の `/tf_static` を
    後から参加しても受け取れた（起動後 0.1 s）。引いて `rigidtform3d` にするのは 1 周期あたり 1.16 ms（周期 50 ms の 2.3 %）。
  - 図はない（値の受け渡しを足しただけのため）。

### 96. MATLAB（CR_debug）の後輪間中心を今の時刻の TF にし、引けないときに警告する

- 目的（ユーザー指示）：後輪間中心（Plant）は時刻を付けずに `/tf` を引いていた（＝木の中の一番新しい刻みの値で、ekf_localizer の F = 2 により
  出した時刻の 20〜40 ms 先の予測値）。これを MATLAB の今の時刻の値にする。引けないときは最新の TF を使い、LiDAR・Plant とも警告を出す。
  Plant に使った TF の stamp を残す。
- やったこと（whill_common_matlab の `cr_debug`、`SensorFetcher`）：
  - Plant：引く直前に `ros2time(node, "now")`（Gazebo・再生は `/clock`）を取り、その時刻の map → base を引く（ekf_localizer が出す刻みの補間）。
    引けなければ最新の TF。使った TF の stamp を `Plant.Stamp` [s] に入れる（引けなければ `[]`）。`data.Now`（受け取った直後の時刻）は変えない。
  - 警告：点群の stamp で引けない・点群が古い（今との差が `lidarStampThreshold` 以上）ときと、Plant を今の時刻で引けないときに、毎回 `warning` を出す
    （ID `CR_debug:LidarTfFallback`・`CR_debug:PlantTfFallback`。`main.m` の `warning('off','all')` の後でも出るように `setTfTree` で有効にする）。
    文には理由と、代わりに使った TF の stamp（無ければ「no TF yet」）を入れる。
- 結果（実機 blue の `blue_spin5_20261016_160557` を `replay_matlab.sh` で再生、1828 周期）：
  - 警告は起動直後だけ：Plant 199 回（195 回は `/clock` が来る前、4 回は EKF が `/tf` を出す前）、LiDAR 5 回（古い 2 回・TF が無い 3 回）。
    EKF が出し始めてから（200 周期目以降の 1629 周期）は、Plant も点群も指定の時刻で引けなかった周期は 0。
  - `Plant.Stamp − data.Now` は中央値 0 ms、5 % 点 −5.2 ms、最小 −14.9 ms、正（最新の TF に替えた周期）は 0（再生の時刻は `/clock` の刻みなので
    同じ周期の 2 つの時刻はたいてい同じ値）。
  - 図はない（時刻の選び方を変えただけのため）。

### 97. RViz（localization2.rviz）に TF の表示を足す

- 目的（ユーザー指示）：RViz で TF（map・base・velodyne など）を見えるようにする。あわせて、今の赤い矢印が何かを確かめる。
- やったこと（lidar_localization の `rviz/localization2.rviz`）：TF の表示（`rviz_default_plugins/TF`。名前・座標軸・親子の矢印、全フレーム、
  `Marker Scale` 1）を足した。Humble の TF 表示にはフレーム名の絞り込みが無いので、Gazebo では車輪などのフレームも出る（`Frames` で個別に消せる）。
- 赤い矢印：`PoseWithCovariance` の表示で `/current_pose`（NDT の `pcl_pose` を launch が付け替えたもの）。`pose_output_frame: lidar`（4 つの環境とも）
  なので **NDT の解そのもの = map から見た LiDAR（velodyne）の姿勢**で、base ではない。共分散は 0 なので楕円は出ない。fitness で `/ndt_pose` を
  出さなかった点群の解と、`/initialpose` で与えた姿勢もここに出る。
- 結果：Gazebo（`env:=gazebo`）で起動し、RViz の Global Status は Ok、TF の表示に車体まわりのフレームが出た（下。右は車体まわりの拡大）。
  起動時の視点は TopDownOrtho でなく Orbit になっていた（RViz2 が設定の一部を起動時に効かせない件。53〜57）。

![RViz の TF 表示](dev_log_images/97_rviz_tf.png)
![車体まわりの拡大](dev_log_images/97_rviz_tf_zoom.png)

### 98. RViz の矢印を EKF の推定値（/ekf_odom）にする

- 目的（ユーザー指示）：RViz の赤い矢印を、NDT の解（`/current_pose`、LiDAR の姿勢）から EKF の推定値にする。表示するのは base の姿勢の
  `/ekf_odom`（`/ekf_pose` は使わない）で、NDT の矢印は消す（どちらもユーザーが選んだ）。
- やったこと（lidar_localization の `rviz/localization2.rviz`）：`PoseWithCovariance`（`/current_pose`）の表示を `Odometry`（`/ekf_odom`、名前
  `EKF (/ekf_odom)`）に置き換えた。`Keep` 1（最新の 1 つだけ）、`Position Tolerance`・`Angle Tolerance` 0（毎回描き直す。既定の 0.1 だと
  それだけ動くまで矢印が止まる）、矢印の形・色・共分散の表示は前の NDT の矢印と同じ。
- 結果（Gazebo、`env:=gazebo`）：RViz（`rviz2`）が `/ekf_odom` を reliable で購読し、ekf_localizer の配信とつながった。中身は map → `base_footprint`
  （開始位置で x 80.06・y 7.03・z 12.34）と共分散（x の分散 2.7e−3）。画面はロック中で撮れなかったので、画像はない。

## 2026-11-19

### 99. MATLAB（CR_debug）で LiDAR の姿勢を毎周期引き直し、LIDAR_pose にまとめる

- 目的（ユーザー指示）：点群と LiDAR の姿勢を組にする処理（前の組を持ち越す・待つ・最新の TF と組にする）が複雑だったので、毎周期最新の点群を受け取り、
  今の時刻との差がしきい値未満なら点群の stamp の TF、以上なら今の時刻の TF を引く形にする。あわせて estimator に渡す変数を整理する。
- やったこと（whill_common_matlab の `cr_debug`）：
  - `SensorFetcher`：点群は TF が無くても毎周期 `data.LIDAR` に入れる。LiDAR の姿勢は毎周期引き直す（前の周期の値を持ち越さない）。
    引けなければ最新、TF が 1 つも無ければ `LIDAR_pose = []`。点群の stamp で引けなかった周期は警告（`CR_debug:LidarTfFallback`）。
  - `data.LIDAR_pose` のフィールドを X, Y, Z, Roll, Pitch, Yaw, `Stamp`（使った TF の stamp）, `tform`（取付 base → velodyne。前の `data.tform_velodyne`）,
    `NDT_info`（前の `data.NDT_info`）にした。
  - やめたもの：
    - `data.LIDAR_new`：新しい点群かは stamp の変化で分かる。
    - `LIDAR_latest_tf`：`LIDAR_pose.Stamp` が点群の stamp と違うかで分かる。
    - `LIDAR_waiting`。
    - `data.Now`：同じ今の時刻が `Plant.Stamp` に入る。
    - `Plant.info`。
  - `/localization_debug` を sensor(7) から sensor(5) のトピックに移した。sensor(5) だけで `NDT_info` が入り、`main.m` の sensor は元の 1〜6 に戻った。
  - しきい値 `lidarStampThreshold` は 0.2 s にした（ユーザーが選んだ）。0.1 s だと、ふつうの走行でも点群の最後の周期が 0.1 s を越えて、今の時刻の TF に切り替わったため（下の表）。
  - 図（`myplotResult`）：
    - 点群の古さは `Plant.Stamp` − 点群の stamp（古い記録は `data.Now`）。
    - NDT の情報は `LIDAR_pose.NDT_info`（古い記録は `NDT_info`）。
    - 新しい点群は stamp の変化で判定する。

    localization_tools の `matlab/check_cr_debug.m`・`check_cr_debug_plot.m`・`plot/plot_cr_debug_pairs.py` も新しい形に合わせた。
- 結果（Gazebo の `gazebo_spin5_20261016_111637`（106 s、その場で 5 周）を `replay_matlab.sh` で再生）：

  | | 変更前（`f59421d`） | 変更後 0.1 s | 変更後 0.2 s |
  |---|---|---|---|
  | 周期 | 2411 | 2413 | 2424 |
  | 点群のある周期（うち姿勢なし） | 2199（姿勢が無いと渡さない） | 2213（18） | 2216（18） |
  | 姿勢の付いた新しい点群 | 1026 | 1025 | 1029 |
  | 点群の stamp 以外の TF を使った周期 | 1 | 37 | 0 |
  | 同じ点群で途中から姿勢が変わったもの | 0 | 36（yaw 中央値 5.4°・最大 8.3°、xy 最大 0.10 m） | 0 |
  | 点群の古さ（全周期）平均 / 最大 | 56.0 / 116 ms | 50.7 / 110 ms | 53.3 / 109 ms |
  | 点群の古さ（新しい点群の周期）平均 | 29.6 ms | 23.1 ms | 25.9 ms |
  | `NDT_info`・`tform` のある周期 | 2199・2365 | 2195・2195 | 2198・2198 |
  | 警告 LiDAR / Plant | 18 / 212 | 55 / 218 | 18 / 226 |

  - 0.1 s で切り替わった 36 個は、どれもその点群の最後の周期（古さ 100〜110 ms）。止まっているときの変化は 1 mm 以下。
    回っているとき（約 1 rad/s）は、yaw が約 1 rad/s × 0.1 s ずれる。
  - 点群の古さは、ふつうの走行で最大 109〜116 ms（LiDAR 10 Hz の間隔 100 ms ＋ MATLAB の周期のずれ）。0.2 s ならふつうの走行では切り替わらない。
  - 0.2 s の警告：
    - LiDAR 18 回：すべて起動直後で、EKF が `/tf` を出す前（古さ 0.06 s）。
    - Plant 226 回：`/clock` が来る前 208 回、EKF の前 18 回。
  - 姿勢の無い点群 18 周期も起動直後だけ。古さの差は MATLAB の 20 Hz と LiDAR の 10 Hz のずれ方による回ごとのばらつき。
  - 図 10 枚・動画（2197 フレーム）が作れた。下は 0.2 s の点群の古さ（青：毎周期、橙：新しい点群を受け取った周期）。

![点群の古さ（Gazebo spin5、しきい値 0.2 s）](dev_log_images/99_lidar_age_gazebo_spin5.jpg)

## 100（2026-11-19）ekf_localizer のオドメトリのノイズを指定の値にそろえる

- 目的：オドメトリの観測ノイズを指定の値にする（ユーザー指示）。
- やったこと：`localization_bringup` の `param/{blue,red,white,gazebo}/ekf_localizer.yaml` の 3 項目を変えた。
  - `R_odom`：`[0.00608, 0.000992]` → `[1.0e-8, 1.0e-8]`
  - `odom_noise_alpha`：`[0, 0, 0, 0]` → `[1.0e-6, 1.0e-3, 1.0e-6, 1.0e-3]`
  - `odom_noise_tau`：`[0, 0]`（変えず。指定の値と同じ）
  - コメントの「R_odom は実機 blue の値」を外した。`ekf_localizer` のコードは変えていない（既定の R_odom は従来の値のまま）。
- 結果：走らせて確かめていない（ユーザー指示で確認の実行は不要）。数値の効果は未評価。

## 101（2026-11-19）ekf_localizer のコードの既定値をオドメトリのノイズの指定の値にする

- 目的：コードの既定値も項目 100 の yaml と同じにする（ユーザー指示。yaml の無い起動でも同じ値になる）。
- やったこと：`ekf_localizer` の `OdomModel::Params` の既定値を変えた。`r` を [1e-8, 1e-8]（旧 [6.08e-3, 9.92e-4]）、`alpha` を [1e-6, 1e-3, 1e-6, 1e-3]（旧 0）。README の表も直した。
  テストのうち既定値を前提にした 2 つ（`FixedWhenAlphaAndTauAreZero`・`AccelTermsFromPreviousMessage`）は、`alpha` を 0 に明示した（式の確認が目的のため）。
- 結果：`./deploy.sh --test ekf_localizer` で gtest 45 件すべて通過（0 failures）。最初は既定値を前提にした 3 件が落ちた。数値の再生評価はしていない。

## 102（2026-11-19）イメージを再ビルドして test を作り直す

- 目的：101 までの変更（オドメトリのノイズの既定値）を含むイメージでコンテナ `test` を動かす（ユーザー指示）。
- やったこと：`docker compose build` → `docker compose up -d --force-recreate` → `./deploy.sh`。`.bash_history`・`.rviz2`・`.ssh/known_hosts`・`.gitconfig` を戻した。
- 結果：
  - イメージ `localizer_maehara:latest`（`59029279881c`）。9 パッケージの `colcon build` が通り、ekf_localizer の既定値と bringup の yaml が新しい値になっているのを確かめた。
  - ビルドは約 1 時間 5 分かかった（いつもは約 10 分）。ROS 2 desktop を入れる apt の段がキャッシュを使わずに走った
    （ベースの ubuntu:22.04 と Dockerfile は同じなので、ビルドキャッシュの記録が消えていたとみられる）。加えて `archive.ubuntu.com` の取得が遅く
    （180 MB に 43 分・69.6 kB/s、`Ign:`（約 60 s のタイムアウト）が 29 回）、この段だけで 3533 s。
  - `./deploy.sh --test ekf_localizer`：gtest 45 件すべて通過。
  - 通信：`ROS_DOMAIN_ID=11`、`/root/fastdds_localhost.xml`、`rmw_fastrtps_cpp`。`demo_nodes_cpp talker` を起動して調べると、UDP は 3 つとも 127.0.0.1
    （10168・10169・送信用 48877）、TCP なし、239.x のマルチキャストにはどのインターフェースでも参加していない。

## 103（2026-11-19）MATLAB の ros2tf で時刻を指定して引いた TF が線形補間かを確かめる

- 目的：CR_debug が点群の stamp で `getTransform(tftree, 親, 子, stamp)` を引いたとき、前後の TF の線形補間になっているかを確かめる（ユーザー指示。MATLAB R2024b）。
- やったこと：localization_tools に `matlab/check_tf_interpolation.m` を作った（ホストで `-batch`、`ROS_DOMAIN_ID=98`、録画・Gazebo は要らない）。
  - MATLAB の 2 つのノードで、片方から既知の TF を送り、もう片方の `ros2tf` で SensorFetcher と同じ `canTransform` → `getTransform` で引く。
  - 送る TF：map → base_link を 1 s おきに 3 つ（xyz と roll・pitch・yaw を変える。2 つ目の区間は yaw 150° → -120° で ±180° をまたぐ）、base_link → velodyne を `/tf_static`。
  - 0〜2 s を 0.05 s おき＋キーフレームの ±1 ms（45 個）で引き、lerp+slerp（最短経路）・lerp+nlerp・Euler 線形・前の TF のままと比べた。
  - 気づいたこと：R2024b の `sendTransform` に TransformStamped の配列を 1 回で渡すと、受け側の木には最初の 1 つしか入らなかった（1 つずつ送れば全部入る）。
- 結果（MATLAB 24.2.0.2923080 (R2024b) Update 6）：時刻を指定した `getTransform` は**位置は線形、回転は最短経路の slerp** の補間と一致した。

  | 補間 | 位置の最大誤差 [m] | 回転の最大誤差 [deg] |
  |---|---|---|
  | lerp + slerp（期待） | 9.9e-16 | 3.8e-14 |
  | lerp + nlerp | 9.9e-16 | 4.5 |
  | Euler 線形 | 9.9e-16 | 179.8 |
  | 前の TF のまま | 2.25 | 150.4 |

  - map → velodyne（lerp+slerp の map → base_link に static の取付を掛けたもの）とも一致（位置 1.2e-15 m、回転 3.9e-14°）。
  - 区間の外（最初の TF の 10 ms 前・最後の TF の 10 ms 後）は `canTransform` が false、`getTransform` はエラー `ros:mlros2:tf:SourceTimeOutsideBuffer`
    （外挿しない。CR_debug はこのとき今の時刻か最新の TF に切り替える）。
  - 下の図の上は yaw（灰：期待の slerp、橙：Euler 線形、青の点：getTransform）、下は getTransform と各補間の回転の差。

![ros2tf の時刻指定の補間（R2024b）](dev_log_images/103_tf_interpolation_R2024b.png)

## 104（2026-11-19）ros2tf の sendTransform に配列を渡すと最初の 1 つしか送られない

- 目的：103 で、`sendTransform` に TF の配列を渡すと受け側に最初の 1 つしか入らなかった。どこで落ちるのかを切り分ける（ユーザー指示）。
- やったこと：MATLAB の 2 つのノードで（`ROS_DOMAIN_ID=97`）、受け側に `ros2tf` に加えて `/tf`・`/tf_static` を生の `tf2_msgs/TFMessage` で購読する
  `ros2subscriber` を置いた。送り方を 5 通り変え、線に出たメッセージと `canTransform` を見た（一度きりの調べなのでスクリプトはリポジトリに入れていない）。
- 結果：配列を渡すと、**送る側が 1 つ目の TF だけを入れた TFMessage を 1 つ出していた**。受け側は TFMessage に 3 つ入っていれば 3 つとも入れる。
  R2024b（24.2.0.2923080 Update 6）・R2026a（26.1.0.3346908 Update 5）で同じだった。

  | 送り方 | 線に出た TFMessage | 受け側で引けたもの |
  |---|---|---|
  | A：`sendTransform(配列)`、同じ子・時刻 3 つ | 1 個（中身 1 つ目だけ） | 1 つ目だけ |
  | B：`sendTransform(配列)`、子 3 つ・同じ時刻 | 1 個（中身 1 つ目だけ） | 1 つ目だけ |
  | C：`ros2publisher` で TFMessage 1 つに 3 つ | 1 個（中身 3 つ） | 3 つとも |
  | D：`sendTransform` を 1 つずつ 3 回 | 3 個（各 1 つ） | 3 つとも |
  | E：`sendTransform(配列, UseStatic=true)`、子 3 つ | 1 個（中身 1 つ目だけ） | 1 つ目だけ |

  - エラーも警告も出ない。`ros2tf` のヘルプには「scalar message or a message list」とあり、配列が渡せることになっている。
  - whill_common_matlab・localization_tools で `sendTransform` を使っているのは 103 の `check_tf_interpolation.m` だけで、これは 1 つずつ送っている。
    CR_debug は受けるだけなので影響しない。

## 105（2026-11-19）実際の ekf_localizer の TF で MATLAB の補間を確かめる（tf2 は同じ刻みを置き換えない）

- 目的：103 は合成した TF だった。実際の ekf_localizer の `/tf` で、MATLAB の `ros2tf` の `getTransform`（時刻指定）が線形補間かを確かめる（ユーザー指示。R2024b）。
  - ekf_localizer は 20 ms 刻みの TF を 1 メッセージに 3 つ入れ、同じ刻みを 3 回送る（72）。
- やったこと（localization_tools）：
  - `matlab/replay_tf_interpolation.sh`（ホスト）を作った。`matlab/check_tf_interpolation_ekf.m` を先に起動し、`RECORD=0` の `replay_outputs.py` で録画を再生する（`ROS_DOMAIN_ID=99`）。
  - MATLAB は再生の間 `ros2tf`（`BufferTime` を再生の長さ以上）に溜めながら、`/tf` もそのまま記録する。
  - 再生が終わったら、次の時刻で map → base を引き、記録した TF から計算した 3 つの補間と比べる。
    - 引く時刻：点群の stamp、刻みの中点、刻みちょうど。
    - 比べる補間：最後に届いた値どうし、最初に届いた値どうし、前の刻みは最後・後の刻みは最初の値。
    - 点群の stamp では map → velodyne も引き、取付を掛けて比べる。
  - 図は `matlab/plot_tf_interpolation_ekf.m`（.mat から描き直せる）。四元数の計算は `matlab/TfMath.m` にまとめ、103 の `check_tf_interpolation.m` も使う
    （まとめた後も 103 と同じ値）。
  - 103 の `check_tf_interpolation.m` に「同じ時刻を送り直したとき」を足した。コンテナの C++ の tf2（`ros-humble-tf2` 0.25.24）でも、
    Python の `tf2_ros.Buffer` で同じ並びを試した（一度きりなのでリポジトリには入れていない）。
- 結果：`getTransform` は、刻みの間では**前の刻みの最後に届いた値と、後の刻みの最初に届いた値**を lerp + slerp していた。
  2 つの録画の 1.4 万回の引きがすべて誤差 1e-13 以下で一致した。刻みちょうどでは最後に届いた値が返った。
  72 の「後から届いた値で置き換わる」は、刻みちょうどの時刻でしか成り立たない。

  | | Gazebo `gazebo_spin5_20261016_111637` | 実機 blue `blue_spin5_20261016_160557` |
  |---|---|---|
  | 刻み（すべて 20 ms 間隔）・3 回届いた刻み | 5130・5126 | 3804・3800 |
  | 同じ刻みの最初と最後の値の差（中央値 / 最大） | 2.0e-5 / 0.108 m、0.0045 / 3.5° | 1.9e-3 / 0.059 m、0.054 / 2.4° |
  | 点群の stamp：前は最後・後は最初の値との差（最大） | 0 m・5.7e-14°（1040 個） | 0 m・5.7e-14°（1029 個） |
  | 点群の stamp：最後どうしとの差（最大） | 0.091 m・2.2°（728 個がずれる） | 0.059 m・1.2°（989 個） |
  | 刻みの中点：前は最後・後は最初の値との差（最大） | 0 m・7.0e-14°（5129 個） | 0 m・7.6e-14°（3803 個） |
  | 刻みちょうど：最後に届いた値との差（最大） | 0 m・1.1e-13°（5130 個） | 0 m・1.0e-13°（3804 個） |
  | map → velodyne（点群の stamp。上の補間 × 取付） | 1.4e-14 m・5.7e-14° | 2.0e-15 m・6.4e-14° |

  - 同じ時刻を送り直した確認：
    - 送る順：Z（x −1）、A1（0）、B1（1）、B2（1.2）、A2（0.1）、B3（1.5）、C（2）。
    - MATLAB R2024b と C++ の tf2 で 5 つとも同じ値になった。
      - A ちょうど 0.1、B ちょうど 1.5（最後の値）。
      - Z と A の中点 −0.5（A は最初の値）、A と B の中点 0.55（A2 と B1）、B と C の中点 1.75。
    - 最後の値で置き換えるなら、Z と A の中点は −0.45、A と B の中点は 0.8 になる。
  - 一番古い刻みちょうど（C++ の確認の t=10）は最初の値が返った。tf2 が同じ時刻を置き換えずに、先に入った値の手前に重ねて並べると考えると、すべての結果が説明できる（ソースは読んでいない）。
    - その時刻以前で一番手前の値は、前の刻みの最後の値。
    - そのひとつ手前の値は、後の刻みの最初の値。
  - 点群の stamp で、実際の補間（前は最後・後は最初）と、最後に届いた値どうしの補間の差：

    | | 位置 中央値 / 95 % / 最大 | 回転 中央値 / 95 % / 最大 | 1 mm 以上 | 0.1° 以上 |
    |---|---|---|---|---|
    | Gazebo | 2.0e-6 / 2.8e-3 / 0.091 m | 1.9e-4 / 0.086 / 2.2° | 6.2 % | 4.5 % |
    | blue | 1.1e-3 / 7.3e-3 / 0.059 m | 0.028 / 0.21 / 1.2° | 51.6 % | 19.8 % |

  - 大きな差は、NDT の観測で値が直った刻みの前後で出る。
    - 後の刻みは、最初に送った値（2 刻み先の予測。直る前）のまま補間に使われる。
    - 上の図は、同じ刻みの最初と最後の値の差が一番大きい 120 ms（灰：最後の値、橙：最初の値、青：getTransform と前は最後・後は最初の線）。
  - C++ の tf2 も同じ動きなので、NDT の初期値（点群の stamp の TF）・RViz も同じ値を引いているとみられる。
  - 直していないもの：
    - ekf_localizer の README・`docs/ekf_flow.md`・`ekf_localizer_node.cpp` のコメント、localization_bringup の `docs/node_graph.md` には「置き換わる」と書いたまま
      （ekf_localizer はユーザーの指示があるときだけ変える）。CLAUDE.md は直した。
  - 実機の再生はホストの `rmem_max` が 208 kB のままだった。点群が落ちていれば NDT の結果は変わるが、補間の確認には影響しない。

![実際の ekf_localizer の TF と MATLAB の補間（Gazebo spin5、R2024b）](dev_log_images/105_tf_interpolation_ekf_gazebo_spin5.png)

![実際の ekf_localizer の TF と MATLAB の補間（実機 blue spin5、R2024b）](dev_log_images/105_tf_interpolation_ekf_blue_spin5.png)

## 106（2026-11-20）rviz2 が ekf_localizer の TF をどう引いているかを、rviz2 の中で確かめる

- 目的：105 では「C++ の tf2 も同じなので RViz も同じ値を引いているとみられる」と推測にとどめた。rviz2 が実際に引いた値と、どの時刻で引くかを確かめる（ユーザーの質問「rviz2 側はどうか」）。
- やったこと：
  - コンテナと同じ版のソース（rviz 11.2.29、tf2・tf2_ros 0.25.24）を読んだ。
    - tf2 の `TimeCache::insertData` は、同じ stamp の値の手前に新しい値を入れる（まったく同じ値は入れない）。
      `findClosest` は、t 以前で一番手前の値（前の刻みの最後に届いた値）と、そのひとつ手前の値（後の刻みの最初に届いた値）を返す。
      t = 0 は先頭（一番新しい刻みの最後の値）、一番古い刻みちょうどは末尾（最初の値）。105 の決まりはソースのとおりだった。
    - rviz2 の点群（`localization2.rviz` の PointCloud2、Decay Time 0）は、受け取ったときに点群の stamp で引いた姿勢で描き続ける（引き直さない）。
    - 視点の Target Frame（`base_link`）と TF の表示は、描画のたびに最新（時刻 0。Time の SyncMode 0）で引く。
    - `/ekf_odom`（Odometry）と地図は map のままなので、TF の補間は関係ない。
  - localization_tools に `rviz/` を作った（コンテナの中で実行）。
    - `rviz/tf_hook.cpp`：rviz2 に `LD_PRELOAD` で入れ、tf2 に入った TF（`BufferCore::setTransform`）と引いた TF（`lookupTransform`）を 1 行ずつ書く（値は変えない）。
      libtf2 は plugin から dlopen で読まれるので、元の関数は `libtf2.so` のハンドルから引く。
    - `rviz/replay_rviz_tf.sh`：rviz2（`use_sim_time`）を起動して `RECORD=0` の `replay_outputs.py` で再生し（`ROS_DOMAIN_ID=99`）、終わったら解析する。
    - `rviz/check_rviz_tf_interpolation.py`：引いたときに入っていた TF から決まりの値を計算して、rviz2 の値と比べる。点群の stamp で引いたものは、
      再生の後の値（後から届いた分も入れた決まりの値＝105 で MATLAB が引いた値、最後に届いた値どうしの補間）とも比べる。
    - フックの確認：105 の送り直しの並びを Python の `tf2_ros.Buffer`（中身は C++ の BufferCore）に入れた。記録した値も解析の決まりの値も
      0.1、1.5、−0.5、0.55、1.75 になった。
  - 録画は 105 と同じ（Gazebo `gazebo_spin5_20261016_111637`、実機 blue `blue_spin5_20261016_160557`）。
- 結果：rviz2 が引いた値は、引いたときに入っていた TF での tf2 の決まりとすべて一致した（差 1.3e-13° 以下）。

  | | Gazebo | blue |
  |---|---|---|
  | rviz2 の tf2 に入った刻み（3 回届いた刻み） | 5128（5124） | 3700（3696） |
  | 点群：描画に使う値（2 回目）と再生の後の決まりの値の差（最大） | 1.4e-14 m・6.4e-14°（1041 回） | 2.0e-15 m・8.3e-14°（1426 回） |
  | 点群：描画に使う値と最後に届いた値どうしの補間の差（95 % / 最大） | 1.2e-4 / 0.044 m、0.024 / 1.6° | 7.6e-3 / 0.041 m、0.21 / 1.2° |
  | 点群：上の差が 1 mm 以上・0.1° 以上 | 2.0 %・1.8 % | 50.8 %・20.1 % |
  | 点群：描画のために引いたとき届いていた回数（前・後の刻み） | 3・3 が 791、3・2 が 248 | 3・3 が 1391、3・2 が 34、2・3 が 1 |
  | 最新（時刻 0）で引いた回数・その刻みが届いていた回数 | 16915 回・1 回だけ（記録の数え方の都合の 1 回を除く） | 9644 回・1 回だけ（同じく 1 回を除く） |
  | 最新：その刻みの最後に届いた値との差（95 % / 最大） | 2.9e-3 / 0.10 m、0.18 / 3.0° | 0.011 / 0.042 m、0.32 / 3.6° |

  - **rviz2 の点群は、105 で MATLAB が再生の後に引いた値と同じ姿勢で描かれている**（前の刻みの最後・後の刻みの最初の値の補間）。
    - 描画のために引くときには、後の刻みもほとんど 3 回届いている。それでも補間に使われるのは最初の値（2 刻み先の予測。NDT で直る前）。
    - 上の図は、最後に届いた値どうしの補間との差が一番大きい点群を挟む 120 ms。blue の 67 ms の点群は、60 ms の最後の値から 80 ms の最初の値（橙、−3.1°）への線の上にあり、
      80 ms の最終的な値（灰、−6.7°）とは違う。
  - **視点（Target Frame `base_link`）と TF の表示は、一番新しい刻みの、まだ 1 回しか届いていない値**（今より 20〜40 ms 先の予測）で動く。
    - その刻みが後で直った値との差は、95 % で数 mm・0.2〜0.3°、最大 10 cm・3.6°。図の緑の白抜きの菱形は橙の四角（最初の値）に重なる。
  - rviz2 は点群 1 つにつき、同じ stamp で 2 回引く。
    - 1 回目は tf2_ros の MessageFilter の `waitForTransform`（TF が揃ったときに `tf2_ros::Buffer` が引いて future に入れる。この値は使わない）。
    - 2 回目は、rviz2 がメインのスレッドで点群を処理するとき（`FrameManager::getTransform`）。この値で描く。
    - 2 回の間は中央値 1.4〜2.0 ms・最大 11 ms。その間に TF が入った組は約 140 個あり、blue では値が最大 6.7 mm・0.098° 違った。
    - 1 回目の値だけを見ると、blue の 54 回が再生の後の値と違った（TF がまだ揃っていなかった。最大 7.5 mm・0.29°）。
  - blue では 40 個の点群が 2 回目を引かれず、描かれなかった。2 回のかたまり（18.8〜19.5 s、42.2〜43.5 s）で、rviz.log の MessageFilter の「queue is full」と時刻が合う。
  - フックの数え方の都合（tf2 に入れ終わってから記録の番号を増やす）で、その間に引いた回は、引いた後の番号より 1〜3 個先の TF まで入っていたとみると一致した
    （Gazebo 6 回、blue 62 回）。
  - 直していないもの：105 と同じ（ekf_localizer の README・`docs/ekf_flow.md`・ノードのコメント、localization_bringup の `docs/node_graph.md` は「置き換わる」のまま）。
    CLAUDE.md の RViz の項は直した。
  - 実機の再生はホストの `rmem_max` が 208 kB のままだった（105 と同じ。補間の確認には影響しない）。

![rviz2 の中で引いた ekf_localizer の TF（Gazebo spin5）](dev_log_images/106_rviz_tf_gazebo_spin5.png)

![rviz2 の中で引いた ekf_localizer の TF（実機 blue spin5）](dev_log_images/106_rviz_tf_blue_spin5.png)

## 107（2026-11-20）同じ再生で、CR_debug（MATLAB）と rviz2 が点群の stamp で引く TF を点群ごとに比べる

- 目的：106 で、rviz2 は点群を「前の刻みの最後・後の刻みの最初に届いた値の補間」で描くと分かった。CR_debug の `data.LIDAR_pose` も、
  走りながら同じ値を得ているかを、同じ再生で点群ごとに確かめる。
- やったこと：
  - `matlab/replay_cr_debug_rviz.sh`（ホストで実行）：MATLAB R2024b で `matlab/check_cr_debug.m` を先に起動し、購読ができたら、コンテナで
    `rviz/replay_rviz_tf.sh`（フックを入れた rviz2 と再生。`ROS_DOMAIN_ID=99`）を動かす。
  - `check_cr_debug.m` に次を足した：実機の録画（`MODE`・`COLOR`・`SIM_TIME`）、`READY_FILE`・`STOP_IDLE`、`TEST_POSES`。
    `TEST_POSES` には、周期ごとに `LIDAR_pose`（X〜Yaw・Stamp）と `getSensorData` の前・後の CLOCK_MONOTONIC を書く。
  - `rviz/compare_rviz_cr_debug.py`：CR_debug の各周期の値を、次の 3 つと比べる。
    - rviz2 が描いた値（同じ点群の 2 回目）
    - 再生の後の決まりの値
    - 最後に届いた値どうしの補間
  - 点群の stamp で引けずに最新の TF を使った周期は、そのときの tf2 の最新（一番新しい刻みの最後の値）と、点群の stamp の値の両方と比べる。
  - 時刻は CLOCK_MONOTONIC でそろえる（フックの `steady_clock` と、MATLAB の `java.lang.System.nanoTime`）。
  - 録画は 105・106 と同じ。ホストの `rmem_max` は 208 kB のまま。
- 結果：点群の stamp で引けた周期では、CR_debug の値と rviz2 が描いた値がすべて一致した。違いが出たのは、TF が遅れて届いたときだけ（blue）。

  | | Gazebo | blue |
  |---|---|---|
  | CR_debug の周期（点群の stamp で引いた周期・点群の数） | 2517（2195・1026） | 1926（1605・1443） |
  | rviz2 が描いた点群・両方が点群の stamp で引いた点群 | 1039・1026 | 1447・1387 |
  | 点群の stamp で引いた値：rviz2 が描いた値との差（最大） | 0 m・4.5e-14° | 0 m・4.5e-14° |
  | 同じく、再生の後の決まりの値との差（最大） | 1.4e-14 m・1.2e-13° | 1.8e-15 m・1.0e-13° |
  | 同じく、最後に届いた値どうしの補間との差（95 % / 最大） | 2.2e-4 / 0.092 m、0.040 / 2.5° | 7.8e-3 / 0.016 m、0.21 / 0.95° |
  | 最新の TF を使った周期（起動時の 1 回を除く） | 0 | 19 |
  | 同じく、点群の stamp の値との差（最大） | — | 0.16 m・48° |
  | 姿勢の無い周期（起動時。TF が 1 つも無い） | 18 | 6 |

  - 同じ点群を引き直した周期（Gazebo 1169 回、blue 162 回）も一致した。
    - その点群で最初の周期に CR_debug が引き終えたのは、rviz2 が描くために引いた時刻の中央値 18 ms 後だった。
  - **TF が遅れて届くと、扱いが違う**（blue）。
    - rviz2 の tf2 には、TF が 0.3〜2.0 s 届かない間が 5 回あった（3.5、14.1、15.1、65.7、68.2 s）。
    - 刻みは抜けていない。止まっていた間の刻みは、3 ms ほどの間にまとめて届いた。ekf_localizer は出していて、届くのが遅れた。
    - rviz2 は TF を待つ。待っている点群が溢れると捨てる（「queue is full」4 回、描かなかった点群 64 個）。届いてから描いた点群は、決まりの値だった。
    - CR_debug は待たずに最新の TF を使う（警告 `CR_debug:LidarTfFallback`）。
      - 14.1 s は CR_debug にも TF が届かなかった。0.8 s の間の 17 個の点群に 14.10 s の TF を使った。
      - その場で回っているので、点群の stamp の値との差は 1 個ずつ増えて、最大 0.16 m・48° になった。
    - 59.9 s は CR_debug だけ TF が遅れた（rviz2 には 100 ms 先の刻みまで届いていた）。2 個の点群が 1.0°・4.1° 違った。
    - rviz2 だけ TF が遅れた間（3.5〜4.9、15.1〜16.9、65.8、68.2〜68.9 s）は、CR_debug の方が 39〜1886 ms 早く TF を受け取っていた。
      その 88 周期の値は正しかった。
    - 遅れた理由は未確認。次のように推測している。
      - blue の点群（321 kB）は、ホストの受信バッファ（`rmem_max` 208 kB）より大きい。
      - そのため、同じソケットで受ける `/tf` のパケットも落ち、reliable の再送を待った。
      - Gazebo の点群は 155 kB で、遅れは無かった。
  - 起動時、最初の TF の stamp より前の点群（Gazebo・blue 1 個ずつ）は、そのときの一番新しい刻みの値を使った。
    これは tf2 の最新（一番新しい刻みの最後に届いた値）と一致した。
  - rviz2 の側の結果（`summary.txt`）は 106 と同じ。引いた値はすべて tf2 の決まりと一致した。

![同じ再生で CR_debug と rviz2 が点群の stamp で引いた TF（Gazebo spin5）](dev_log_images/107_rviz_cr_debug_gazebo_spin5.png)

![同じ再生で CR_debug と rviz2 が点群の stamp で引いた TF（実機 blue spin5。黄は最新の TF を使った周期）](dev_log_images/107_rviz_cr_debug_blue_spin5.png)

## 108（2026-11-20）受信バッファを 8 MB にして blue を流し直す（107 の TF の遅れ）

- 目的：107 の blue では TF が最大 2 s 遅れて届き、CR_debug が古い TF を使った。遅れの理由が、ホストの受信バッファ
  （`rmem_max` 208 kB）より大きい点群（321 kB）かを確かめる。
- やったこと：ユーザーが `net.core.rmem_max`・`rmem_default` を 8 MB にした（ホストとコンテナで確認）。107 と同じ録画を
  `matlab/replay_cr_debug_rviz.sh`（出力 `blue_spin5_rmem8m`）で流し直した。変えたのは受信バッファだけ。
- 結果：TF の遅れは無くなり、CR_debug は点群の stamp で引けない周期が無くなった（起動時の 1 回を除く）。

  | blue spin5 | 208 kB（107） | 8 MB |
  |---|---|---|
  | rviz2 の tf2 に TF が届く間隔（最大） | 1983 ms（100 ms 以上が 5 回） | 34.5 ms |
  | rviz2：点群の stamp で引いた点群・描いた点群 | 1511・1447 | 1511・1511 |
  | rviz2：「queue is full」（起動時を含む） | 4 | 1（起動時、最初の TF より前の点群） |
  | CR_debug：受け取った点群・点群の stamp で引いた点群 | 1469・1443 | 1499・1491 |
  | CR_debug：最新の TF を使った周期（起動時の 1 回を除く） | 19（最大 0.16 m・48°） | 0 |
  | CR_debug：rviz2 より先に TF を受け取った周期 | 88 | 0 |
  | 点群の stamp で引いた値：rviz2 が描いた値との差（最大） | 0 m・4.5e-14° | 0 m・4.5e-14° |

  - 107 の遅れは、受信バッファから点群があふれ、同じソケットで受ける `/tf` も落ちて再送を待ったためとみてよい（1 回ずつの比較）。
  - 106 の blue（208 kB）で描かれなかった 40 個の点群（18.8〜19.5 s、42.2〜43.5 s）も、同じ時刻に TF が 1.3 s・1.9 s 遅れていた。
  - 8 MB では、CR_debug が点群の stamp で引いた 1622 周期すべてで、値は rviz2 が描いた値と同じだった。引いた時刻に rviz2 の tf2 に入っていた TF での
    決まりの値とも合った。CR_debug が引き終えたのは、rviz2 が描くために引いた時刻の中央値 19 ms 後（−21〜64 ms）。
  - 受信バッファは `sysctl -w` なので、再起動すると 208 kB に戻る。実機の録画を再生するとき・実機で動かすときは、先に確かめる（CLAUDE.md）。

![受信バッファ 8 MB で、同じ再生で CR_debug と rviz2 が点群の stamp で引いた TF（実機 blue spin5）](dev_log_images/108_rviz_cr_debug_blue_spin5_rmem8m.png)

## 109（2026-11-26）CR_debug の TF の引き方を getNewTf で選べるようにする

- 目的：CR_debug（MATLAB）の sensor(5) で、最新の TF を使うか、点群の stamp の時刻の TF を使うかを設定で選べるようにする（ユーザー指示）。
- やったこと：
  - whill_common_matlab（`cr_debug` の 2ea880c、`cr_debug_sip` の d061f3b。中身は同じ）：
    - `main.m` に `getNewTf`（`cfg.getNewTf`、既定 false）を足した。時間のしきい値 `lidarStampThreshold`（0.2 s）はやめた。
    - `Plant` は getNewTf によらず**最新**の map → base にした（旧：今の ROS の時刻。引けなければ最新）。警告 `CR_debug:PlantTfFallback` はやめた。
    - `data.LIDAR_pose` は、false なら点群の stamp の map → velodyne（引けなければ最新を使い、警告 `CR_debug:LidarTfFallback`）、true なら最新の map → velodyne。
    - 今の時刻が要らなくなったので、`setTfTree` に ROS のノードを渡すのをやめた。
    - `+plotter` はコメントを合わせ、点群の古さの図の縦軸を `Plant TF stamp - point cloud stamp [ms]` にした
      （`Plant.Stamp` が最新の TF の stamp なので、予測の先読みの分だけ大きく出る）。
    - `cr_debug_sip` の `main.m` にも `getNewTf` を入れた（f3ee238。SIP 版の変更と同じ commit）。
  - localization_tools（c2bc766）：`check_cr_debug.m`・`check_cr_debug_plot.m`・`check_sip.m` に環境変数 `GET_NEW_TF` を足した（`TEST_LIDAR_THRESHOLD` はやめた）。
    `check_cr_debug.m` は `Plant.Stamp` と今の ROS の時刻も記録し、`Plant.Stamp` − 今の時刻と、`LIDAR_pose.Stamp` が `Plant.Stamp` と同じ周期の数を表示する。
- 結果：上の commit の内容から書いた項目で、検証の数値は commit に無い。図は無し。

## 110（2026-11-26）CR_debug の SensorFetcher の整理・角度の連続化・try/catch の廃止

- 目的：`+bridge/+CR_debug/SensorFetcher.m` の LiDAR・Matching・SLAM（sensor 1・4・5）の部分を整理し、角度を前の周期から連続にして、
  TF を引くときの例外を握りつぶさないようにする（ユーザー指示）。
- やったこと（`cr_debug` と `cr_debug_sip` で同じファイル）：
  - 整理：毎周期の検査 2 つ（LiDAR が必須、実機で sensor 4 は不可）をコンストラクタに移し、tftree が空かの検査は消した。受信ループをセンサの `for` にして
    `nostd` を消した。`lookup(parent, child, varargin)` にまとめて `lookupMap` を消した。LiDAR の姿勢を `lidarPose`、NDT の情報を `ndtInfoOf` に出した。
    `Plant` の元は、sensor 4 なら真値、そうでなく sensor 5 なら最新の map → base とした。`Plant` への代入は `pose` のフィールドのループにした。
  - 角度の連続化（動きが変わる）：`Plant` と `LIDAR_pose` の Roll・Pitch・Yaw を、前の周期の**調整後**の値に最も近い角度にする（`continueAngles`。
    前の値は別々に持ち、姿勢が引けない周期は更新しない）。調整前の値を保存していた `AngleAdjstment` は消した。角度は ±π に収まらなくなる。
  - `lookup` の try/catch を廃止した（`canTransform` が false なら `[]`。例外は呼び出し元へ出る）。
  - 読んで確かめた：`Plant.Yaw`・`LIDAR_pose.Yaw` を使う側（SIP の Estimate2・Control3・mcmpc2・RealTimePlotter・`+plotter`・`myPlotter` など）に、
    ±π を前提にした所は見つからなかった（sin・cos・`eul2rotm` に入れる、`atan2(sin, cos)` で丸めた差をとる、
    予測経路どうしの差をとる（今の yaw は打ち消える）、値をそのまま記録して描く、のいずれか）。
- 結果：`SensorFetcher.m` は 316 行 → 287 行。検証はしていない（ユーザー指示）。図は無し。

## 111（2026-11-26）localization_tools の反映漏れ・コンテナの git・`replay_matlab.sh` の実行権

- 目的：各リポジトリが最新かを確かめ、見つかった差を直す（ユーザー指示）。
- やったこと：
  - 全リポジトリを fetch して比べた。GitHub より遅れたものは無かった。109 の localization_tools の c2bc766 が未 push だったので push し、
    コンテナ `test` にも反映した（`./deploy.sh localization_tools`）。
  - c2bc766 で `matlab/replay_matlab.sh` の実行権が落ちていた（100755 → 100644）ので戻した（1cfa413）。
  - コンテナの `localization_tools` の git は HEAD が 232224a のままで、14 ファイルがステージされていた（`sync.sh push` は `.git` を写さない）。
    反映の後に `git fetch` と `git reset origin/main` で GitHub の main に合わせた。
- 結果：コンテナの `localization_tools` は 1cfa413 でステージ・変更とも 0。`replay_matlab.sh` は引数なしで実行すると使い方が出る（再生はしていない）。
  `localization_bringup` の `param/gazebo/` の yaml 2 つはコンテナだけの編集があり、そのまま残した。図は無し。

## 112（2026-11-26）TF の送り直しの説明と、オドメトリのノイズの既定値の記述を直す

- 目的：105・106 で「直していないもの」だった「同じ刻みは置き換わる」の記述と、100・101 の後も古いままだった CLAUDE.md の既定値を直す（ユーザー指示）。
- やったこと：
  - TF の送り直し：「tf2・`ros2tf` は同じ stamp を置き換えずに重ねて持ち、刻みの間は前の刻みの最後に届いた値と後の刻みの最初に届いた値の補間」に直した。
    - `ekf_localizer`：`README.md`・`docs/ekf_flow.md`、`tf_grid.hpp`・`ekf_localizer_node.hpp`・`ekf_localizer_node.cpp` のコメント。
    - `localization_bringup`：`docs/node_graph.md`、`param/{gazebo,blue,red,white}/ekf_localizer.yaml` のコメント。
  - CLAUDE.md のノイズの既定値：`R_odom` を [1e-8, 1e-8]、`odom_noise_alpha` を [1e-6, 1e-3, 1e-6, 1e-3] にし、blue の値なのは Q・P_init・R_ndt だけにした。
- 結果：コメントを除いた C++ 3 ファイルと、読み込んだ yaml 4 つの値は、変更前と同じ。推定を起動中だったので、コンテナ `test` への反映（`deploy.sh`）・ビルドはしていない。
  コンテナの `localization_bringup` の `param/gazebo/{lidarslam,pcl_localization}.yaml` にはコンテナだけの編集（111）がある。図は無し。

## 113（2026-11-26）ekf_localizer に ndt_stamp_mode を足す（NDT の観測の時刻を stamp か受け取った時刻から選ぶ）

- 目的：NDT の観測の時刻に、EKF が `/ndt_pose` を受け取った時刻を使えるようにし、stamp との比較対象にする（ユーザー指示。普段は使わない（20）という方針は変えない）。
- やったこと：
  - `ekf_localizer`：`ndt_stamp_mode`（`stamp` 既定 / `receipt` / `auto`）と `ndt_stamp_auto_threshold`（0.1 s）を足した。意味は `odom_stamp_mode` と同じで、
    選んだ時刻から `ndt_delay` を引く。時刻の選択は `selectStamp` にまとめ、オドメトリと共通にした。
    `auto` の 10 s ごとのログは観測の種類ごとに出す（`RCLCPP_INFO_THROTTLE` は呼び出し箇所で間隔を共有するので、自前で間隔を測る。始めの 1 回はすぐ出る）。
  - `localization_bringup`：4 環境の `ekf_localizer.yaml` に 2 項目を足した（`stamp`・0.1）。README・`docs/node_graph.md` を直した。
- 結果：
  - 起動中の推定に触れないよう、コンテナの別の作業場所でビルドした。gtest 45 件すべて通過。
  - `ROS_DOMAIN_ID=99` で、v = 1 m/s の直進を合成し、NDT の解を lag 秒遅れ（stamp は点群の時刻）で送った（一度きりの確認なのでスクリプトは残していない）。
    推定の x と真の x の差は直近 2 s の平均。

  | `ndt_stamp_mode` | lag [s] | x の差 [m] | ログ |
  |---|---|---|---|
  | `stamp` | 0.3 | 0.0000 | |
  | `receipt` | 0.3 | −0.3007（−v·lag） | |
  | `auto` | 0.3 | −0.3005 | NDT の 95 / 95 で受け取った時刻（12.5 s の回） |
  | `auto` | 0.03 | 0.0000 | ログ（始めの 1 回）は受け取った時刻 0 / 1 |
  | `stamp` | 2.0 | −0.87 | `older than the history` の WARN（`history_length` 1 s を超える） |
  | `receipt` | 2.0 | −2.0004 | WARN なし |
  | `wrong`（不正な値） | 0.3 | 0.0000 | WARN を出して `stamp` |

  - `auto` を NDT とオドメトリの両方にした回は、それぞれの数がログに出た。
  - コンテナ `test` の `ros2_ws` への反映（`deploy.sh`）はしていない（推定を起動中）。録画の再生での `stamp` と `receipt` の比較はしていない。図は無し。

## 114（2026-11-26）112・113 をコンテナ test に反映する

- 目的：起動中の推定を止めて、`ekf_localizer`・`localization_bringup` の変更を `test` に反映する（ユーザー指示）。
- やったこと：
  - 起動していた `localization.launch.py env:=gazebo` を SIGINT で止めた（NDT・EKF・RViz とも終了を確かめた）。
  - コンテナだけの編集がある `param/gazebo/{lidarslam,pcl_localization}.yaml`（111）を退避し、`./deploy.sh --test ekf_localizer localization_bringup` のあと戻した。
  - `rviz:=false` で短く起動して確かめ、止めた。
- 結果：ビルドと gtest 45 件は通過。2 つの yaml の差分は退避したものと一致した（install はシンボリックリンクなので戻した内容が使われる）。
  起動ログと `ros2 param get` で `ndt_stamp_mode` は `stamp`、EKF は NDT で初期化して `/ekf_odom` を出した。推定は止めたまま。図は無し。

## 115（2026-11-26）drive に速度指令を送らない manual を追加

- 目的：実機を手で動かしながら録画だけできるようにする（ユーザー指示）。これまでの `drive` は必ず速度指令を送り、ジョイスティックを倒すと中断した。
- ユーザーに確認したこと：実機用。自己位置推定が動いていなくても、表示して録画を続ける。
- やったこと：
  - `drive/drive_test.py`：動き `manual` を追加（`profiles.yaml` には書かない）。指令の publisher を作らず、Enter か Ctrl-C（SIGTERM）まで待つ。
    始めに姿勢（`/tf` の map → base）の有無と、publish するノードが無い録画のトピックを表示する。`_phases.txt` は `manual` と `stop`。`--list` にも出す。
  - `drive/run_test.sh`：`gazebo manual` は実行しない。実機の `tee` を `tee -i` にした（今までは Ctrl-C で `tee` が先に終わり、
    「止めた：Ctrl-C」が表示にもログにも残らなかった。録画の停止はできていた）。
- 結果（`test` は NVIDIA ドライバの更新で起動できないので、同じイメージのネットワークを切った使い捨てコンテナで、blue のトピックと `/tf` を
  合成して確かめた。実機では未確認）：
  - ホストから・コンテナの中からの Enter と Ctrl-C のどれでも、終了コード 0 で録画が止まり、`_phases.txt`・`_drive.log`・`_info.yaml` が残った。
    `cmd_vel` は publisher 0、受けた数 0。
  - `/tf` が無いときは「届いていない（録画は続ける）」、何も publish していないときも録画して終わる（0 件の録画は一覧の日時が 2262 年になる）。
  - `gazebo manual` と、同じ bag 名は止まる。bag 名を省くと `blue_manual_<日時>`。`plot_drive_paths.py`・`bags_list`・`drive_list blue manual` も使えた。
  - 今までの走行（`spin`）の Ctrl-C は、録画が止まり、ログに「止めた：Ctrl-C」が残るようになった。
- `test` への反映（`sync.sh push`）はまだ。ホストの `libnvidia-egl-wayland` が 1.1.24 になり、コンテナは 1.1.23 を探して起動できない
  （ホストでのリンク作成が要る。sudo）。図は無し。

## 116（2026-11-27）MATLAB の図にフィットネススコアを足す・動画の凡例・angle_diff の図の名前

- 目的（ユーザー指示）：CR_debug の図（`myplotResult`）にフィットネススコアの推移を足す（地図を引数で渡さなければスキップ）。動画の凡例のカッコの補足をやめる。
  angle_diff の図の名前を中身に合わせる。実験データ 20261126 の総研の 2 つ（EKF あり・なし。地図 `soken_20261119-163430.pcd`）に図のプログラムを写して描く。
- ユーザーに確認したこと：no_ekf は `20261126_195537_soken_benchmark_no_ekf`（指定の `200148_..._no_ekf` は無い）。フィットネススコアは MATLAB が
  受け取った点群と LiDAR の姿勢の組から計算する（NDT が送った score は描かない）。angle_diff は値を変えず図の名前だけ変える。
- やったこと：
  - whill_common_matlab（`cr_debug`）`+plotter/myplotResult.m`：引数 `MAPfile` を足した（省く・空ならスキップ、無いファイルなら警告してスキップ）。
    新しい点群の周期の点群と `LIDAR_pose` の組で、点群を地図に重ねた各点から地図の最近傍点までの距離の二乗の平均 [m²]（PCL の `getFitnessScore` と同じ。
    点群は pcl_localization と同じく 0.1 m のボクセル（`pcdownsample` の gridAverage）・水平距離 0.1〜100 m、地図は間引かない。`KDTreeSearcher`）を
    `fitness_score` に描く。点群の stamp の TF が引けず最新の TF を使った組は点（`Latest TF used`）。
    angle_diff の図は `Rotation magnitude difference`（初期値と NDT の解のそれぞれの回転の大きさの差。2 つの姿勢の間の角度ではない。ファイル名は `ndt_angle_diff` のまま）。
  - `+plotter/myplotPointCloudVideo.m`：凡例を Map・Scan・Trajectory・Vehicle center・Heading・LiDAR にした（カッコの補足をやめた）。
  - `main.m`：`myplotResult(Datadir,cfg,mapFile)`。localization_tools の `matlab/check_cr_debug_plot.m` も `MAP` を渡す。
  - 2 つのフォルダに `myplotResult.m`・`myplotPointCloudVideo.m` を写し（10-16 の実験データと同じ置き方）、R2026a の `-batch` で
    `myplotResult(pwd, [], 'map/soken_20261119-163430.pcd')`・`myplotPointCloudVideo(pwd, 同じ地図)` を実行した（`result/` の図と動画を上書き）。
- 結果：
  - 地図を渡さないと `no map, fitness score skipped` と出て、ほかの図は今までどおり描けた。
  - 間引いた点数は MATLAB 8687〜8924、NDT の `downsampled_points` 8749〜8848（始めの 5 周期。NDT_info は最新のものなので同じ点群とは限らない）。

  | 記録 | 組 | 最新の TF を使った組 | フィットネススコア 平均・中央値・最大 [m²] | 点群の stamp の TF の組 / 最新の TF の組の平均 | NDT が送った score の平均 |
  |---|---|---|---|---|---|
  | EKF あり（200148） | 407 | 0 | 0.0231・0.0228・0.0482 | 0.0231 / — | 0.0229 |
  | EKF なし（195537） | 360 | 184（51 %） | 0.0295・0.0270・0.0704 | 0.0244 / 0.0343 | 0.0237 |

  - EKF ありは MATLAB の姿勢での値が NDT の解での値とほぼ同じ。EKF なしは半分の組で点群の時刻の TF がまだ無く（その点群の NDT の解は点群を
    受け取った後に出る）、一つ前の NDT の解を使うので、走行中に大きくなる。

![EKF あり](dev_log_images/fitness_score_soken_ekf.jpg)
![EKF なし](dev_log_images/fitness_score_soken_no_ekf.jpg)
![動画の凡例（EKF あり、10 s）](dev_log_images/video_legend_soken_ekf.png)

## 117（2026-11-27）myplotResult の文字を computation_Time にそろえ、NDT のフィットネススコアを別の図にする

- 目的（ユーザー指示）：116 で描き直した図の文字が小さすぎるので、computation_Time（DataPlotter）に大きさを合わせる。NDT のフィットネススコアも別に出す。
- 原因：`myplotResult` は図の大きさと文字を MATLAB の既定のまま描いていた。`main.m` では先に DataPlotter が既定（groot）の文字を 17 pt・LaTeX にするので
  computation_Time と近かったが、116 では DataPlotter を通さずに `-batch` で描いたので、既定の図が 14.7 × 8.8 in（jpeg 2202 × 1327）と大きく、文字は 10 pt だった。
- やったこと（whill_common_matlab `cr_debug` の `+plotter/myplotResult.m`）：
  - `newFigure`：図を 560 × 420 px 相当（5.83 × 4.38 in。jpeg 875 × 657）、目盛 16 pt（軸ラベル・題は 17.6 pt）、LaTeX（図ごとの既定）。
    `saveFigure` で凡例を 13 pt。どれも DataPlotter の `setFigure`（computation_Time）と同じ値で、DataPlotter を通さなくても同じになる。
  - NDT が送った score（`NDT_info.score`、NDT の解での値）を `ndt_fitness_score` に描く（`ndt_matching_time` と同じく NDT_info のある周期。地図は要らない）。
  - 2 つのフォルダ（116）に写し、`myplotResult(pwd, [], 'map/soken_20261119-163430.pcd')` で描き直した（動画はそのまま）。
- 結果：図はすべて 875 × 657。LaTeX の警告は出なかった。NDT の score の平均は EKF あり 0.0229、EKF なし 0.0237 m²（116 と同じ）。
  `LiDAR_age` の縦軸のラベルは長く、図の上端で少し切れる（今までの図も同じ）。

![左上が computation_Time、上段右 2 つが EKF ありの fitness_score と ndt_fitness_score、下段は EKF なしの fitness_score・LiDAR_age・Position](dev_log_images/myplot_font_soken.png)

## 118（2026-11-27）myplotResult の長い縦軸のラベルを短くする

- 目的（ユーザー指示）：117 で文字を大きくしたら、`LiDAR_age` の縦軸のラベルが図の上端で切れたので短くする。同じく上端に届いていた
  `LiDAR_pair_interval`・`ndt_angle_diff` も短くした。
- やったこと（whill_common_matlab `cr_debug` の `+plotter/myplotResult.m`）：`Plant TF stamp - point cloud stamp [ms]` → `Point cloud age [ms]`、
  `Interval between new LiDAR pairs [ms]` → `New pair interval [ms]`、`Rotation magnitude difference [deg]` → `Angle [deg]`（凡例は Rotation magnitude difference のまま）。
  2 つのフォルダ（116）に写して描き直した。
- 結果：3 つとも図の中に収まった（上段が EKF あり、下段が EKF なし）。

![左から LiDAR_age・LiDAR_pair_interval・ndt_angle_diff](dev_log_images/myplot_short_labels_soken.png)

## 119（2026-11-30）ekf_localizer：過去の刻みの TF をやめる（`tf_past_steps` を廃止）、時計の巻き戻りで EKF を戻す、文書の整理

- 目的（ユーザー指示）：ekf_localizer の見直しの案のうち、時計の巻き戻り・文書の食い違い・`package.xml`・スレッドの前提・文書の経緯・P の対称化を直す。
  あわせて、今以前の刻みの TF を送り直すのをやめ、`tf_past_steps` を廃止する（パラメータの検査・切り詰めのログ・`tf_past_steps >= 2` の WARN はやらない）。
- やったこと（ekf_localizer）：
  - `tfGridStamps(t_ns, period_ns, future_steps)`：今より後の k0 + 1 〜 k0 + F の刻みだけを返す。`tf_past_steps` を宣言しない
    （渡すと「removed」の WARN を出して使わない）。localization_bringup の 4 環境の `ekf_localizer.yaml` から消した。
  - 時計の巻き戻り：タイマーと各観測のコールバックの最初に `now()` を前回の値と比べ、戻っていたら WARN を出して `LaggedEkf::reset()`・
    最後に配信した時刻・「古すぎる」WARN の時刻・`OdomNoise` の直前の値（新しい `reset()`）を捨てる。jump callback は `/clock` のスレッドから
    呼ばれるので使わない。今までは、戻ると観測が `kTooOld` で捨てられ、配信も `stamp <= last_publish_stamp_` で止まったまま
    （`/initialpose` でも `last_publish_stamp_` が戻らないので直らなかった。`/initialpose` でも戻すようにした）。
  - `kalmanUpdate` の Joseph 形の後に P を対称化（`0.5 (P + Pᵀ)`）。`package.xml` を 11-state に。ヘッダーに「コールバックは executor の単一スレッド」。
  - README・`docs/ekf_flow.md`：TF は「常に配信」でなく初期化した後だけと直し、巻き戻りの章（6 章）を足した。日付付きの経緯を消した（経緯はこの開発ログ）。
  - gtest：`test_tf_grid` を今より後の刻みだけに直し、`OdomNoise` の `reset` のテストを足した（46 件すべて通る）。
- 結果（Gazebo の `gazebo_slalom_20261016_112007` を `replay_outputs.py` で再生。点群の stamp で引く map → base を tf2 と同じ扱いで比べた）：
  - 変更前の 1 回の再生の `/tf` から今以前の刻みを除くと（同じ EKF の値で、過去の刻みだけの差）、点群 440 個で水平 平均 0.013 mm・最大 2.3 mm、
    yaw 平均 0.003°・最大 0.03°。
  - 変更前と変更後の再生の差は水平 平均 0.83 mm・最大 6.7 mm、yaw 最大 0.21°。変更後どうしの 2 回の差（水平 平均 1.2 mm・最大 7.8 mm、
    yaw 最大 0.15°）と同じ程度で、再生ごとのばらつきに埋もれる。変更後の `/tf` は 1 メッセージ 2 個（変更前は 3 個）。
  - 同じ録画を 1 つの起動で 2 回続けて流すと、2 回目で `ROS time jumped back (349.700 s -> 330.350 s): EKF reset.` を出し、73 ms 後に
    NDT で初期化し直した。map → base は 1 回目 1858 個、2 回目 1928 個（2 回目も最後まで出る）。変更前の動きは、コードを読んで判断したもので、再生はしていない。

![点群の stamp で引く TF の差：灰色は変更後の再生 2 回の差、青は同じ再生で過去の刻みの有無だけを変えた差](dev_log_images/119_past_steps_effect.png)

## 120（2026-12-01）トピック名を env.yaml の remappings で変える（whill_odometry の入力も）

- 目的（ユーザー指示）：すべてのトピック名を環境の設定で変えられるようにする。ROS で一般的な launch の remap にし、値は `env.yaml` に書く。
  whill_odometry の入力（車椅子ごとの `motor_speed_ts`）も同じ形にする。
- やったこと：
  - localization_bringup：`env.yaml` に `remappings.<ノード>.<コードの名前>: <トピック>`（ノードは whill_odometry・pcl_localization・scan_matcher・
    graph_based_slam・ekf_localizer・pose_to_tf・rviz）。launch は `DEFAULT_REMAPPINGS`（今まで launch に書いていた付け替え）に env の値を重ねて
    各ノードの remap にし、起動ログに出す。ekf_localizer の `ndt_pose` と pose_to_tf の `pose` は、書かなければ matcher の解の付け替え先につなぐ。
    4 環境の `env.yaml` に使うトピックを全部（今の名前で）書いた。`whill_odometry.yaml` から `input_topic_name` を消した。
  - whill_odometry：入力を相対名 `motor_speed_ts`、出力を相対名 `odom` にした（`input_topic_name` を渡すと WARN を出して使わない）。
    起動時に入力と出力のトピックをログに出す。単体の `odometry.launch.py` は引数 `motor_speed_topic`（既定 red）で付け替える。
  - localization_tools：`replay_outputs.py`（実機）が流す点群と `motor_speed_ts` を `env.yaml` の `remappings` から読む（`env_files.topic`）。
- 結果：
  - env blue（NDT）：whill_odometry が `/Drp5_whill_blue/whill_node/motor_speed_ts` を購読して `/wheelchair/odom` を出し、NDT・EKF のトピックも前と同じ
    名前（`ros2 node info` で確認）。env gazebo（lidarslam）：EKF は `/slam_pose`、scan_matcher は `/velodyne_points` を購読。
  - Gazebo の環境の写しで NDT の `ndt_pose` を `/my_ndt_pose`、`velodyne_points` を `/points` にすると、NDT がその名前で購読・配信し、EKF
    （`use_ekf:=false` のときは pose_to_tf）は `/my_ndt_pose` を購読した。
  - 実機 blue の録画 `blue_spin5_20261016_160557` を `replay_outputs.py` で再生：`/wheelchair/odom` が出て EKF が初期化し、`/ndt_pose` 407 個
    （`rmem_max` が 208 kB のままなので点群は落ちている）。

## 121（2026-12-07）フィットネススコアのヒストグラムと、最大のときの点群地図と点群の図

- 目的（ユーザー指示）：EKF なし（`20261126_195537_soken_benchmark_no_ekf`）のフィットネススコアの推移の図から `Latest TF used` を消す。
  2 つの記録（116）それぞれに、フィットネススコアのヒストグラムと、スコアが最大のときの点群地図と点群（動画と同じ描き方）の図を作る。
- やったこと（whill_common_matlab `cr_debug` の `+plotter/myplotResult.m`。地図を渡したときだけ描く）：
  - `fitness_score`：最新の TF を使った組の点と凡例をやめた。
  - `fitness_score_hist`：MATLAB で計算したフィットネススコア（116）の相対度数のヒストグラム（ビンの幅 0.002 m²、黒の縁取り、平均の縦線）。
  - `fitness_score_max_scan`：スコアが最大の組の点群地図と点群。`myplotPointCloudVideo` の 1 コマと同じ描き方（地図は 0.05 m で間引き、高さは LiDAR から
    −1.0〜1.2 m、自己位置から X ±14・Y ±8 m、凡例も同じ）で、時刻（動画と同じ数え方）とスコアを左上に書く。
  - 2 つのフォルダに写し、`myplotResult(pwd, [], 'map/soken_20261119-163430.pcd')` で描き直した。
- 結果：

  | 記録 | 組 | 平均 [m²] | 最大 [m²]（時刻） |
  |---|---|---|---|
  | EKF あり（200148） | 407 | 0.0231 | 0.0482（9.44 s） |
  | EKF なし（195537） | 360 | 0.0295 | 0.0704（5.60 s） |

  - EKF ありは 0.02〜0.03 m² に集まる。EKF なしは 0.02〜0.03 と 0.035〜0.045 の 2 つの山になり、後者は 116 の「最新の TF を使った組」（平均 0.0343）にあたる。
  - 最大のときの図は、EKF ありでは点群が地図の壁に重なり、EKF なしでは旋回中に一つ前の NDT の解を使っていて、点群が地図から回転してずれている。

![ヒストグラム（左 EKF あり、右 EKF なし）](dev_log_images/fitness_score_hist_soken.png)
![推移（EKF なし。Latest TF used を消した）](dev_log_images/fitness_score_soken_no_ekf_v2.jpg)
![最大のときの点群地図と点群（EKF あり）](dev_log_images/fitness_score_max_scan_soken_ekf.jpg)
![最大のときの点群地図と点群（EKF なし）](dev_log_images/fitness_score_max_scan_soken_no_ekf.jpg)

## 122（2026-12-07）x・y・yaw の推移と、車輪オドメトリの速度・角速度の図。ヒストグラムの平均をやめる

- 目的（ユーザー指示）：フィットネススコアのヒストグラムに平均を入れない。x・y・yaw の推移（左の縦軸 yaw、右の縦軸 x・y）と、
  速度・角速度の推移（1 枚で左右の軸。速度は車輪のオドメトリだけ）の図を作る。
- やったこと（whill_common_matlab `cr_debug` の `+plotter/myplotResult.m`）：
  - `fitness_score_hist`：平均の縦線と凡例をやめた。
  - `Pose_XY_Yaw`：`Plant`（map → base）の X・Y（右の縦軸）と Yaw（左の縦軸）。位置は `Position` と同じく最初の値を引いたもの。
  - `Velocity`：`Plant.odom`（`/<色>/whill_node/motor_speed` から MATLAB が求めた v・ω）の速度（右の縦軸）と角速度（左の縦軸）。
    `odom` が無い記録では描かない。EKF の速度 `/ekf_odom` は MATLAB が購読していないので使えない。
  - 左右に縦軸がある図（`Position`・`Angle` も）は、凡例の `best` が片側の線しか避けず線に重なっていたので、左右の縦軸とも上に範囲の 40 % の
    余白を足して凡例を右上に置く（`legendAboveLines`）。
  - 2 つのフォルダ（116）に写し、`myplotResult(pwd, [], 'map/soken_20261119-163430.pcd')` で描き直した。
- 結果：どちらの記録も、左に 1 周（ω ≈ +1.0 rad/s、yaw 0.1 → 6.3 rad）→ 右に 1 周（ω ≈ −1.0 rad/s）→ 直進（v ≈ 1.07 m/s、X +3.8 m・Y +1.4 m）。
  凡例は線に重ならない。フィットネススコア（平均・最大）は 121 と同じ。

![上 EKF あり（Pose_XY_Yaw・Velocity・Position）、下 EKF なし（Pose_XY_Yaw・Velocity・Angle）](dev_log_images/pose_xy_yaw_velocity_soken.png)
![ヒストグラム（平均なし。左 EKF あり、右 EKF なし）](dev_log_images/fitness_score_hist_soken_v2.png)

## 123（2026-12-07）動作の区間を背景の色で示す。EKF あり・なしで軸の範囲をそろえた図

- 目的（ユーザー指示）：フィットネススコア・x・y・yaw・NDT の計算時間・NDT の初期値と解の角度の差の推移で、そのときの動作が分かるように背景に色を付ける。
  EKF あり・なし（116 の 2 つの記録）で軸の範囲をそろえた図を、今の図とは別に作る（縦軸：上の 4 つ、横軸：フィットネススコアのヒストグラム、時間軸は 0〜18 s）。
- やったこと（whill_common_matlab `cr_debug` の `+plotter/myplotResult.m`）：
  - 動作の区間は MATLAB が送った指令 V（`userLocal.V = [v; ω]`、Control2）の符号で決める：停止・左旋回（Left spin）・右旋回（Right spin）・直進（Straight）
    （後退・曲がりながらの走行も分ける）。周期 i〜j が同じ動作なら T(i)〜T(j+1)。V の無い記録は背景を描かない。
  - `fitness_score`・`Pose_XY_Yaw`・`ndt_matching_time`・`ndt_angle_diff` の背景に `xregion`（透明度 0.2）で描く。色は線（青・橙・緑）と別の色相：
    左旋回 紫・右旋回 桃・直進 黄（dataviz の参照パレット。validate_palette.js で隣どうしの CVD ΔE 17.0、通常 20.5）、停止は無彩色の灰。
    凡例は線と区間をまとめて図の上（軸の外、2 行。図の幅に収まらなければ列を減らす）。ほかの図は今までどおり。
  - 比較：`myplotResult` に記録のフォルダを 2 つ以上渡すと、1 回目に値（フィットネススコアも）を求め、時間軸の中の値と平均をまとめて描いたときの MATLAB の
    自動の範囲を縦軸にして、2 回目にそれぞれ描く（フィットネススコアは計算し直さない）。ヒストグラムはビンの境目もそろえる。平均・ヒストグラムの値は各記録の全体のまま。
    `opts.TimeLim` で時間軸（既定は短い記録の終わりを秒で切り捨て）、`opts.Outputdir` で置き場所。出力を受けない呼び出しでは `ans` を表示しない。
  - 2 つの記録のフォルダの `result` を描き直し、比較は `data/20261126/compare_soken_benchmark/`（`run_compare.m` で描く。記録のフォルダ名ごとに jpeg・eps・fig）。
- 結果：
  - 指令の切り替わり：EKF あり 1.00・7.29・13.60・17.60 s、EKF なし 0.99・7.29・13.59・17.54 s（停止 → 左旋回 → 右旋回 → 直進 → 停止）。
  - そろえた範囲：時間 0〜18 s、フィットネススコア 0.01〜0.08 m²（ヒストグラム 0.010〜0.072 m²）、計算時間 0〜0.05 s、角度の差 0〜6°、yaw 0〜7 rad、x・y −0.5〜4 m。
  - EKF なしは旋回中だけ角度の差が約 2.9°（= 1 rad/s × 点群の周期 0.05 s。初期値が前回の解なので 1 周期分の回転）で、計算時間（〜0.049 s）・
    フィットネススコアも旋回中に大きく、直進では EKF ありと同じくらいに下がる。EKF ありは動作が切り替わった直後（約 1.5・7.7・14 s）に角度の差が 1〜1.7° 出るだけ。

![比較（左 EKF あり、右 EKF なし）：フィットネススコアと x・y・yaw](dev_log_images/compare_soken_fitness_pose.png)
![比較（左 EKF あり、右 EKF なし）：計算時間・角度の差・ヒストグラム](dev_log_images/compare_soken_ndt_hist.png)
![1 つの記録の図（EKF あり。時間軸は記録の長さ）](dev_log_images/phase_background_soken_ekf.png)

## 124（2026-12-07）軸の範囲をそろえた図を各記録の result2 に置く。ヒストグラムの縦軸もそろえる

- 目的（ユーザー指示）：123 の比較の図（`compare_soken_benchmark/` の下）が見つけにくく、ヒストグラムの縦軸（相対度数）がそろっていなかった
  （EKF あり 0〜0.25、なし 0〜0.2。ほかの図の範囲・軸の位置は同じだった）。各記録のフォルダに `result2` を作ってそこに置き、ヒストグラムの縦軸もそろえる。
- やったこと（`+plotter/myplotResult.m`）：記録を 2 つ以上渡したときの既定の置き場所を各記録の `result2`（jpeg・eps・fig）にした（`opts.Outputdir` を渡せば
  今までどおりその下に記録のフォルダ名ごと）。ヒストグラムの縦軸は、そろえたビンで数えた各記録の相対度数をまとめて描いたときの自動の範囲。
  `compare_soken_benchmark/` は `run_compare.m`（result2 に描く）と `myplotResult.m` だけにした（123 の図はごみ箱へ）。
- 結果：2 つの `result2` の 5 つの図は、時間軸 0〜18 s・縦軸（123 と同じ）・ヒストグラムの横軸 0.010〜0.072 m²・縦軸 0〜0.25 がそろい、軸の位置も同じ。

![result2 のヒストグラム（左 EKF あり、右 EKF なし）](dev_log_images/compare_soken_hist_result2.png)

## 125（2026-12-07）階の切り替え（floor_manager）を bringup に入れる。Gazebo で確認

- 目的（ユーザー指示）：`Docker/Docker_backup2` の lidar_localization の作業中の変更（2026-07-10。WheelchairSIP の MATLAB がエレベーターで別の階に
  着いたときに `/floor_change_request` で NDT の地図と初期姿勢を替える `floor_manager_node.py`・`map_config.yaml`）を今の構成に入れる。
  backup2 で今の構成に無いのはこれだけ（Dockerfile 2 つ・lidarslam_ros2・コミット済みの分は統合不要）。まず Gazebo だけ。
- 決めたこと（ユーザー）：
  - `floor_manager` は localization_bringup に置く。地図の表は共通の `param/maps.yaml`（`real`・`gazebo` の節。各環境の `floor_manager.yaml` の `map_set` で選ぶ）。
  - JSON に `z`・`roll`・`pitch` を足す（省略できる。キーが無い・`null`・`[]`・`""` は 0。既存の送り手は x・y・yaw だけ）。姿勢は LiDAR の姿勢。
  - ekf_localizer は変えない（ライフサイクルノードにもしない）。EKF のリセットは既存の `/initialpose` を、NDT の deactivate の後（cleanup の前）に出す
    （新しい階の NDT の解が前の階の EKF の状態に混ざらない。代わりに切り替えの間 TF が出ない）。
  - backup2 の mutex は移さない（NDT は SingleThreadedExecutor で、点群の処理とライフサイクルの遷移が同時に走らない）。
- やったこと：
  - lidar_localization（`pcl_localization_component.cpp`）：`on_activate` で地図を読んでから初期姿勢を入れる（初期姿勢を入れると最後の点群ですぐ合わせるので、
    前は前の地図で合わせていた）。`on_cleanup` で地図の購読・`registration_`・最後の点群・地図と初期姿勢を受けた印を消す。`cloudReceived` は点群が空なら何もしない。
  - localization_bringup：`scripts/floor_manager.py`（要求を確かめる → NDT の `map_path`・初期姿勢をパラメータで入れる → deactivate → `/initialpose` → cleanup →
    launch が configure → activate → active に戻るのを待ってかかった時間をログに出す）、`param/maps.yaml`（`gazebo.SC.building_10.4F` = `SC10_4_0.05.pcd`、`real` は空）、
    4 環境の `floor_manager.yaml`、`env.yaml` の `nodes.floor_manager`（gazebo だけ true）と `remappings.floor_manager`、launch（NDT が cleanup から
    unconfigured に戻ったら configure する。floor_manager は NDT のときだけ起動）。
- 結果（Gazebo。止まっている車椅子、今の位置を要求で送る。図の時刻は EKF のリセットからの壁時計）：
  - 1. 今の送り手と同じ x・y・yaw だけ：z が 0 になり、NDT は z = 0 から合わず（Gazebo の地図は床が z ≈ 12.3 m、LiDAR は z = 13.475 m）、z = 0 のまま
    fitness の警告が続いた（1 回 0.22 s）。EKF もその解で初期化し直した（TF の z −1.14 m）。
  - 2. z を付け、`roll: null`・`pitch: []`：元に戻った（NDT z 13.48 m、TF z 12.34 m。切り替え前と同じ）。切り替えの後の警告 0。
  - 3. x + 0.5 m・yaw + 0.1 rad、roll・pitch も数：最初の解で元の位置に収束（x 80.217 m、yaw 3.136 rad）。
  - かかった時間（要求から NDT が active に戻るまで）：1.22〜1.28 s（deactivate と cleanup 0.04〜0.09 s、configure と activate 1.18〜1.19 s。
    地図（577 万点）の読み込みと取り込みが約 0.4 s、activate の後の最初の解まで約 0.75 s）。TF が出ない間は 1.29〜1.64 s。送り手の 3 s の待ちに収まる。
    NDT が外れて 1 回 0.22 s かかっているときは、サービスの応答が点群の処理の後になり、deactivate まで 0.88 s かかった（テスト 2）。
  - 正しくない要求 10 種（yaw が無い・null、表に無い階・建物、JSON でない、配列、数の文字列 `"80.2"`、`"a"`、`true`、空の building_group）は
    すべて何も変えずに断った（NDT は active のまま）。`""` の roll・pitch は 0 として受けた。2 つ続けて送ると順に処理した（各 1.2 s）。
  - `env:=blue`・`matcher:=lidarslam`・env なしでは floor_manager を起動しない。
- 未決：実機の地図（`maps.yaml` の `real`。送り手の `node_data.json` と同じ座標の地図。backup2 の `map_config.yaml` の名前のファイルはホストに無い）、
  YC7 で使う車椅子の色。送り手は z を送っていない（床が 0 付近でない地図では NDT が合わない）。

![階の切り替え（Gazebo）：EKF の TF（map → base）と NDT の解（LiDAR）の x・z・yaw。黒丸は要求の姿勢](dev_log_images/floor_switch_gazebo.png)

## 126（2026-12-11）推定用の動きの旋回の始まりと終わりを 5 次の多項式でなめらかにし、止まる向きを出発時に合わせる

- 目的（ユーザー指示）：推定用の動き（`calibration/param/motion.yaml`）の旋回の指令がステップだったので、始まりと終わりの 2 s を
  u(t) = u_ref (10s³ − 15s⁴ + 6s⁵)（s = t / 2 s、終わりは 1 − s）で 0 から・0 へ変える（両端で角加速度・躍度が 0）。
  回転を終えたときの向きを出発時にほぼぴったり合わせる。
- やったこと（localization_tools）：
  - `drive/drive_test.py`：区間に `ramp: up / down`（`time` の間、v・ω に 5 次の多項式の倍率を掛ける）と、`ramp: down` の `heading` [deg]
    （走り出してからの向きの変化の合計がこの角度で止まるように、終わりのランプを始める時刻を走行中の姿勢から決める。`HeadingRamp`）を足した。
    ランプに入ってから止まるまでに回る角度の見込み g·|ω|·(T/2 + `heading_response_time`) が残りの角度に届いたらランプに入る。
    倍率 g は「指令が ω に届いてから 2 s 後」から今までの向きの変化 / 指令の積分（長い区間の比）。応答の遅れ `heading_response_time` は
    `drive/config/<target>.yaml` に置く（Gazebo 0.04 s、実機は未測定で 0）。他の動き（`profiles.yaml`）は変えていない。
  - `calibration/motion.py`・`param/motion.yaml`：`spin_ramp_time: 2.0` を足した。始まりのランプ → 1 周目（ランプで回る 22.9° を引く）→ 2・3 周目 →
    4 周目と終わりのランプ（`heading` 1440°）。
  - 推定（`calibrate_mount_scale.py`・`calibrate_noise.py`）は変えていない。ランプの指令は一定でないので区間が `min_len` より短く捨てられ、
    一定の旋回（約 3.9 周分）が 1 区間になる。
- 経過（Gazebo、止まった向きの誤差は真値 `/wheelchair/pose` の旋回の前と止まる区間の平均の差 − 1440°。真値は別のスクリプトで記録）：
  - 遅れを「倍率 × 指令の積分 − 向きの変化」で測り、倍率を 0.5 s の窓の角速度 / 指令にした版：−13.9°。窓の角速度のばらつき 1.5 % が
    指令の積分 27 rad に掛かった。
  - 倍率を長い区間の比にした版：−0.3°、−3.4°。2 回目は走り出しで車体が約 1 s 動かず、その一度きりの不足を遅れとして数えた
    （走り出しの不足と応答の遅れは姿勢からは区別できない）。そこで遅れは設定で与えることにした。
  - `heading_response_time` 0：+0.83°、+0.82°（一定）→ 0.82° ÷ 20.6°/s で 0.04 s にした。
- 結果（`heading_response_time` 0.04 s、2 回。`check/ramp_heading4_20261211_121541`・`121822`）：

  | | 1 回目 | 2 回目 | 今の設定 |
  |---|---|---|---|
  | 止まった向きの誤差（真値 / `/tf`） | +0.11° / +0.25° | +0.08° / +0.16° | |
  | 直進の終わりの左右のずれ（出発時の向き基準、真値） | +0.011 m | +0.006 m | |
  | 取付 x, y | −170.8 mm、−0.6 mm | −171.2 mm、−1.9 mm | −170 mm、0 mm |
  | 取付 yaw | +0.00087 rad | +0.00070 rad | 0 |
  | 旋回の fit rms | 1.8 mm | 2.8 mm | |
  | ω・v の倍率 | 0.9264、1.0004 | 0.9216、1.0001 | 0.922、1.0 |

  - 指令は 0 → 0.4 rad/s・0.4 → 0 と多項式どおり（0.25 s ごとに 0.006、0.041、0.110、0.200 …）。オドメトリは指令に約 0.05 s 遅れて追い、
    終わりは振動なく 0 に収まった（定速の真値は 0.36 rad/s）。
  - 1 回目の録画は cmd_vel の最初の約 0.94 s を取り損ねた（録画の購読が遅れた。走行は普通）。
  - 実機は応答の遅れ・加速度の制限が違うので、走らせて止まった向きのずれ Δ から `heading_response_time` を決める（Δ / 角速度）。

![旋回の始まりと終わりの指令・オドメトリの omega・真値の yaw 角速度（Gazebo、ramp_heading4_20261211_121822）](dev_log_images/calibration_ramp_heading_cmd.png)

![取付の推定（Gazebo、ramp_heading4_20261211_121541）](dev_log_images/calibration_ramp_heading_mount_scale.png)

## 127（2026-12-11）推定用の動きの直進の始まりにも 5 次の多項式のランプを入れる

- 目的（ユーザー指示）：直進の始まりの指令もステップだったので、旋回と同じ u_ref (10s³ − 15s⁴ + 6s⁵) の 2 s のランプにする。
- やったこと（localization_tools）：`calibration/param/motion.yaml` に `straight_ramp_time: 2.0` を足し、`motion.py` で直進の前に `ramp: up` の区間を入れた。
  ランプで進む 0.4 m の分だけ定速を 1 s 短くし（19 s）、道のりは 8 m のまま。直進の終わり（止まる）はステップのまま。推定は変えていない
  （ランプは指令が一定でないので区間に入らない）。
- 結果（Gazebo、`check/ramp_straight_20261211_150340`。前の 2 回は 126 の `ramp_heading4`）：
  - 指令 v は 0.25 s ごとに 0.006、0.041、0.110、0.200、0.290、0.359、0.394、0.400 と多項式どおり。オドメトリと真値は約 0.06〜0.1 s 遅れて追い、
    行き過ぎは無い（定速の真値は平均 0.4000、sd 0.0032 m/s）。ランプの間に進んだのは 0.36 m（遅れの分だけ 0.40 m より短い）。
  - 直進の終わり：真値で前 7.998 m・左右 +0.014 m。旋回の後の止まった向きの誤差は真値 +0.06°。

  | | 今回 | 126 の 1 回目 | 126 の 2 回目 |
  |---|---|---|---|
  | v の倍率 | 1.0003 | 1.0004 | 1.0001 |
  | 直進の区間 | 18.5 s | 19.3 s | |
  | 取付 yaw | −0.00096 rad | +0.00087 rad | +0.00070 rad |
  | インライア / 外れ値（sd） | 117 / 61（0.00225） | 164 / 23（0.00238） | 149 / 45（0.00206） |
  | 取付 x, y | −171.3 mm、−1.5 mm | −170.8 mm、−0.6 mm | −171.2 mm、−1.9 mm |
  | ω の倍率 | 0.9216 | 0.9264 | 0.9216 |

  - 取付 yaw は 3 回とも ±0.001 rad（±0.06°）以内。回ごとの差（約 0.0018 rad）はインライアの標準誤差（約 0.0002 rad）より大きく、走りごとのばらつきと見る
    （ランプの影響かは 1 回では分からない）。

![直進の始まりの指令 v・オドメトリの v・真値の速さ（Gazebo、ramp_straight_20261211_150340）](dev_log_images/calibration_ramp_straight_cmd.png)
