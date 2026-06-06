# simhub dashboard for forza horizon

## 中文

这是一个给 Forza Horizon / 地平线系列使用的 SimHub 原生仪表盘项目。当前成品是 16:9 高分辨率玻璃风格 UI，基准分辨率为 `3840x2160`，用于避免在高分辨率副屏或中控屏上发糊、变形或遮挡。

### 功能

- 中央大挡位、车速、转速条、功率、扭矩、增压和 G 值雷达。
- 左侧四轮温度、轮速、滑移角、综合滑移、滑移率。
- 右侧当前圈、上一圈、最佳圈和悬挂行程。
- 底部燃油、输入通道、车辆等级、PI 和驱动形式。

### 导入

1. 打开 SimHub。
2. 进入 `Dash Studio`。
3. 导入 `simhub dashboard for forza horizon.simhubdash`。
4. 在 Forza Horizon 中开启 `Data Out`，并把 IP/端口设置为 SimHub 接收端口。

## English

This is a native SimHub dashboard project for Forza Horizon. The current output is a 16:9 high-resolution glass-style UI with a `3840x2160` base resolution, intended to stay sharp and avoid stretching or overlapping on high-resolution secondary displays.

### Features

- Center gear, speed, RPM bar, power, torque, boost, and G-force radar.
- Left-side tire temperature, wheel speed, slip angle, combined slip, and slip ratio for all four wheels.
- Right-side current lap, last lap, best lap, and suspension travel.
- Bottom fuel, input channels, car class, PI, and drivetrain.

### Import

1. Open SimHub.
2. Go to `Dash Studio`.
3. Import `simhub dashboard for forza horizon.simhubdash`.
4. Enable `Data Out` in Forza Horizon and set its IP/port to the SimHub receiving port.


The generated files are written to `dist/`, including the `.simhubdash` import package, `.djson` source, preview image, and resource package.
