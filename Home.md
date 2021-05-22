Welcome to the JetsonNANO-Setup-camera wiki!

JetsonでCSIカメラの画像が赤みががるのを修正した設定ファイルに入れ替えます。  
作業するPATHはtmpでもユーザーディレクトリでも問題ないはずです。  

`git clone https://github.com/txracing/JetsonNANO-Setup-camera.git`  

以下のコマンドを実行
```
cd JetsonNANO-Setup-camera
sudo cp camera_overrides.isp /var/nvidia/nvcam/settings/
sudo chmod 664 /var/nvidia/nvcam/settings/camera_overrides.isp
sudo chown root:root /var/nvidia/nvcam/settings/camera_overrides.isp
```
動作確認します  

`gst-launch-1.0 nvarguscamerasrc sensor_id=0 ! nvoverlaysink`
