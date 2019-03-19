# AutoDock Vinaとは
- ファイル形式（pdbqtファイル）の説明（pdbファイルの説明も？）

## 使用ソフト
以下すべて尾形研のワークステーションに導入済ソフトウェアのため，インストール手順等は省略します．時間があったら，自分用の記録もかねて導入マニュアルを別途作成するかもしれないです
- AutoDock Vina
- 
## 必要なファイル等
- レセプターのpdbqtファイル
- リガンドのpdbqtファイル
- Grid Boxの指定
- ドッキング条件などの設定ファイル（configファイル）

## ドッキングシミュレーション手順（リゾチームとGalGN3Dのドッキングシミュレーションを例に）


### 設定ファイル (configファイル) の構成
``` julia


receptor=4hp0A_rot6.pdbqt
ligand=GalGN3D_am1.pdbqt
out=GalGN3D_am1_out2.pdbqt
log=galgn3d2_log.txt

center_x=20.327
center_y=4.949
center_z=-6.185

size_x=32
size_y=21
size_z=15

cpu=4

exhaustiveness = 8
num_modes=100
energy_range=5

```