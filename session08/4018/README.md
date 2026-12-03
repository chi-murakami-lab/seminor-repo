## session08 ��験進捗
### 進捗状況　環境構築中
- [x] 'seminor-repo' のブランチ作成('session08/4018')およびディレクトリ構成・'.gitignore' 設定
- [x] 'SLP-Dataset-and-Code' のクローン及びPyTorch 2.x 互換パッチの適用('main.py')
- [x] RTX 5060 Ti (CUDA 12.8) + Python 3.10 対応の'Dockerfile'の作成
- [] 外付けSSD('D:\SLP')のマウント確認およびDockerイメージのビルド・起動
- [] 'HRpose' ベースライン学修・評価の実行

### 次回再開時のコマンド

'''ruby:bash
cd ~/projects/SLP-Dataset-and-Code
ls /mnt/d/SLP #未マウントなら: sudo mount -t drvfs D: /mnt/d
docker build -t slp-pose:cuda128 .
```
