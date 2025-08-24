# مشروع: TurtleBot3 Navigation + دراسة مقارنة مع Reinforcement Learning

## الهدف

Task1: تشغيل ملاحة TurtleBot3، إنشاء خريطة، وتشغيل الملاحة على الخريطة.

Task2: دراسة الفرق بين الملاحة التقليدية في ROS والملاحة بالـ Reinforcement Learning.

ارفع النتائج على GitHub مع لقطات شاشة.

---

## المتطلبات

- Ubuntu 20.04 + ROS Noetic. يعمل أيضاً مع Ubuntu 22.04 + ROS2 Humble. اختر واحدة فقط.
- مواصفات مناسبة للمحاكاة: 8GB RAM فأكثر.
- Gazebo وRViz.
- اتصال إنترنت للتثبيت.

---

## بنية المستودع المقترحة

```
smartmethods-tb3-navigation/
├─ README.md
├─ maps/                # map.pgm, map.yaml بعد الحفظ
├─ screenshots/         # صور إثبات التنفيذ
├─ configs/             # ملفات إعدادات AMCL و costmap
└─ .gitignore           # استثناء ملفات غير مطلوبة
```

### مثال لملف `.gitignore`

```
*.log
*.bag
*.swp
*.pyc
__pycache__/
.DS_Store
```

---

# Task1: تشغيل TurtleBot3 Navigation (ROS1 Noetic)

### 1) تهيئة البيئة

```bash
echo "source /opt/ros/noetic/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

اختر نموذج الروبوت:

```bash
echo "export TURTLEBOT3_MODEL=burger" >> ~/.bashrc
source ~/.bashrc
```

### 2) تثبيت الحزم المطلوبة

```bash
sudo apt-get update
sudo apt-get install -y \
  ros-noetic-turtlebot3 \
  ros-noetic-turtlebot3-msgs \
  ros-noetic-turtlebot3-simulations \
  ros-noetic-navigation \
  ros-noetic-map-server \
  ros-noetic-slam-gmapping \
  ros-noetic-teleop-twist-keyboard
```

### 3) تشغيل المحاكاة في Gazebo

نافذة 1:

```bash
roslaunch turtlebot3_gazebo turtlebot3_world.launch
```

### 4) تشغيل SLAM لبناء خريطة

نافذة 2:

```bash
roslaunch turtlebot3_slam turtlebot3_slam.launch slam_methods:=gmapping
```

### 5) تحريك الروبوت لجمع الخريطة

نافذة 3:

```bash
rosrun teleop_twist_keyboard teleop_twist_keyboard.py
```

### 6) حفظ الخريطة

```bash
rosrun map_server map_saver -f ~/smartmethods-tb3-navigation/maps/map
```

### 7) تشغيل الملاحة على الخريطة المحفوظة

```bash
roslaunch turtlebot3_navigation turtlebot3_navigation.launch \
  map_file:=$HOME/smartmethods-tb3-navigation/maps/map.yaml
```

### 8) لقطات شاشة مطلوبة (وهمية مكانية)

ضع صور داخل مجلد `screenshots/` مثلاً:

- `screenshots/gazebo_world.png` → صورة للروبوت داخل Gazebo.
- `screenshots/slam_rviz.png` → صورة أثناء بناء الخريطة في RViz.
- `screenshots/saved_map.png` → صورة لملفات الخريطة map.pgm و map.yaml.
- `screenshots/navigation_goal.png` → صورة أثناء تنفيذ Nav Goal.

---

## ملفات إعدادات جاهزة (configs/)

### ملف `configs/amcl.yaml`

```yaml
use_map_topic: true
min_particles: 500
max_particles: 2000
kld_err: 0.05
update_min_d: 0.25
update_min_a: 0.2
resample_interval: 1
transform_tolerance: 0.5
recovery_alpha_slow: 0.001
recovery_alpha_fast: 0.1
```

### ملف `configs/costmap_common_params.yaml`

```yaml
obstacle_range: 2.5
raytrace_range: 3.0
footprint: [[-0.17, -0.17], [-0.17, 0.17], [0.17, 0.17], [0.17, -0.17]]
inflation_radius: 0.5
observation_sources: scan
scan: {sensor_frame: base_scan, data_type: LaserScan, topic: /scan, marking: true, clearing: true}
```

---

## نسخة مختصرة: Task1 على ROS2 Humble (Ubuntu 22.04)

### تثبيت

```bash
sudo apt-get update
sudo apt-get install -y ros-humble-desktop \
  ros-humble-turtlebot3 \
  ros-humble-turtlebot3-simulation \
  ros-humble-slam-toolbox \
  ros-humble-nav2-bringup

echo "export TURTLEBOT3_MODEL=burger" >> ~/.bashrc
source ~/.bashrc
```

### تشغيل المحاكاة

```bash
ros2 launch turtlebot3_gazebo turtlebot3_world.launch.py
```

### تشغيل SLAM وحفظ الخريطة

```bash
ros2 launch slam_toolbox online_async_launch.py
ros2 run nav2_map_server map_saver_cli -f ~/smartmethods-tb3-navigation/maps/map
```

### تشغيل الملاحة

```bash
ros2 launch nav2_bringup navigation_launch.py use_sim_time:=True \
  map:=$HOME/smartmethods-tb3-navigation/maps/map.yaml
```

---

# Task2: مقارنة Navigation Stack و Reinforcement Learning

(تم التفصيل سابقاً في الفروق الأساسية والجداول)

---

## ماذا ترفع على GitHub

- `README.md` هذا الملف.
- مجلد `maps/` مع `map.pgm` و`map.yaml`.
- مجلد `screenshots/` مع صور وهمية مكانية.
- مجلد `configs/` مع ملفات إعدادات AMCL وcostmap.
- ملف `.gitignore`.

---

## خطوات الرفع على GitHub

```bash
git init
git add .
git commit -m "Task1 + Task2 + configs + screenshots"
git branch -M main
git remote add origin https://github.com/<username>/smartmethods-tb3-navigation.git
git push -u origin main
```

---

## قائمة تحقق

- الصور موجودة في `screenshots/`.
- الخريطة محفوظة داخل `maps/`.
- ملفات الإعدادات موجودة داخل `configs/`.
- المستودع جاهز للنشر.

