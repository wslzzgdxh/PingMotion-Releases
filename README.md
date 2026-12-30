# PingMotion Android 模型 v1

High 使用 PingMotion-50.zip，Ultra 使用 PingMotion-100.zip。可在 v0.12.0 应用内下载，也可选择导入对应的 ZIP。文件包含压缩后的模型权重，不包含训练视频和用户数据。

MoveNet SinglePose Lightning v1 与 MediaPipe Pose Landmarker Heavy 来自 Google。RTMW 384 × 288 来自 OpenMMLab MMPose。原始模型依据 Apache License 2.0 提供，见 TensorFlow-LICENSE.txt。此处对权重作了分组量化与格式转换，保留部分层原始精度。

- https://www.kaggle.com/models/google/movenet/tfLite/singlepose-lightning/1
- https://storage.googleapis.com/mediapipe-models/pose_landmarker/pose_landmarker_heavy/float16/1/pose_landmarker_heavy.task
- https://download.openmmlab.com/mmpose/v1/projects/rtmw/onnx_sdk/rtmw-dw-x-l_simcc-cocktail14_270e-384x288_20231122.zip
