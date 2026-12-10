# Session 09 実験報告（4018）

## 1. WHAT（実施内容・構築したシステム）
- **目的**: 寝具による遮蔽（オクルージョン）下での人物姿勢推定の検証
- **データセット**: SLP (`danaLab`, 長波赤外線 `IR` 画像, カバー条件: `uncover`, `cover1`, `cover2`)
- **モデル**: `HRpose` (HRNet-W32 ベース, パラメータ数: 約2,853万, 演算量: 9.48 GFLOPs)
- **出力**: 全身14関節の2Dヒートマップ予測・座標推定および PCKh@0.5 評価

## 2. HOW（実行環境・パイプライン）
- **Host / GPU**: Windows 11 + WSL2 (Ubuntu 26.04) / NVIDIA GeForce RTX 5060 Ti
- **Container**: Docker (CUDA 12.8 + Ubuntu 22.04 + Python 3.10 + PyTorch 2.x)
- **実行コマンド**:
```bash
python main.py --modelConf config/HRpose.conf --ds_fd /datasets --output_dir ./output --mod_src IR --cov_li uncover cover1 cover2 --batch_size_pGPU 60 --n_thread 8 --if_pinMem --start_epoch 0 --end_epoch 10 --trainIter 25
```

## 3. 評価結果（PCKh@0.5）
- **詳細ログ**: `logs/train_logs.txt` を参照
