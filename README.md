# MuJoco 点云数据集
该repo在Python 3.10下测试。需要有backend渲染库 **egl/osmesa/glfw**

## 安装依赖
```sh
pip install -r requirements.txt
```

## 渲染要求
 ### 方案 A：GPU + EGL 离屏渲染— 需要 NVIDIA 驱动、能跑 nvidia-smi
 适用：有 NVIDIA GPU 且驱动/容器运行时配好（nvidia-smi 正常）  
 - 安装 EGL 相关库
  ```sh
  sudo apt update
  sudo apt install -y libegl1 libegl-dev libgles2-mesa-dev libgl1-mesa-dev libglib2.0-0
  ```
 - 设置环境变量
  ```sh
  export MUJOCO_GL=egl
  export MUJOCO_EGL_DEVICE_ID=0
  ```
### 方案 B：纯 CPU 离屏渲染（OSMesa）
适用：无卡/不想依赖驱动；MuJoCo、PyBullet、OpenGL 离屏渲染。
 - 安装依赖
  ```sh
  sudo apt update
  sudo apt install -y libosmesa6 libosmesa6-dev libgl1-mesa-dev libglib2.0-0 patchelf
  ```
 - 设置环境变量
  ```sh
  export MUJOCO_GL=osmesa
  export MESA_GL_VERSION_OVERRIDE=3.3
  ```
## 采集数据
```sh
python collect_pipeline.py collect \
  --xml robot_model/trs_so_arm100/so_arm100.xml \
  --nsample 3000 \
  --out_pcd_dir data/so_arm100/pointcloud \
  --out_json_dir data/so_arm100/motor \
  --res_w 640 --res_h 480 \
  --sampling continuous \
  --seed 42 --start_index 1 \
  --depth_max 3.0 \
  --workers 4 --backend auto --resume
```
## 制作H5
```sh
python collect_pipeline.py make-h5 \
  --pc_dir "data/so_arm100/pointcloud" \
  --motor_dir "data/so_arm100/motor" \
  --out_root data/so_arm100/H5 \
  --npoints 20000 --voxel_size 0.001 \
  --workers 32 --dtype float32 \
  --val_frac 0.05 --test_frac 0.05
```
## 复写归一化
```sh
python collect_pipeline.py add-norm \
  --root data/so_arm100/H5 --mode global --scope all \
  --anchor origin \
  --dtype float32 --overwrite --dump_global \
  --export_ply 10 --export_dir data/so_arm100/norm_samples
```