# 电影院自助售票机（Self-service Ticketing Kiosk）

EBU5304 软件工程课程作业：基于 Java Swing 的电影院自助售票系统。

## 功能

- **购票流程**：欢迎页 → 影片列表 → 场次选择 → 选座 → 确认出票
- **影片与场次**：从 `films.xml` 加载影片信息、海报、时长、票价与当日场次
- **座位选择**：可视化座位图；支持成人 / 儿童 / 老人 / 学生票型，颜色区分
- **票价折扣**：儿童 5 折、老人 8 折、学生 8.5 折（学生票需输入学号）
- **票据打印**：确认后生成票号并支持打印
- **日报表**：管理入口可查看当日售票统计，支持发送邮件相关操作

## 技术栈

| 项目 | 说明 |
|------|------|
| 语言 | Java |
| GUI | Swing（`CardLayout` 切换界面） |
| 数据 | XML（`films.xml`） |
| 测试 | JUnit 4（`KioskControllerTest`） |

## 项目结构

```
EBU5304/
├── films.xml              # 影片与场次数据
├── images/                # 影片海报
└── src/
    ├── Kiosk.java                 # 程序入口与界面容器
    ├── KioskController.java       # 业务逻辑（加载影片、订单、报表等）
    ├── Film.java / Ticket.java / Seat.java
    ├── GUIWelcome.java            # 欢迎页
    ├── GUIListFilm.java           # 影片列表
    ├── GUIListScreening.java      # 场次列表
    ├── GUIListSeat.java           # 选座
    ├── GUIConfirmTicket.java      # 确认票据
    ├── GUIReport.java             # 日报表
    └── KioskControllerTest.java   # 单元测试
```

## 运行方式

需安装 JDK 8 或更高版本，并在项目根目录执行（保证能读到 `films.xml` 与 `images/`）：

```bash
# 编译
javac -d out src/*.java

# 运行（工作目录为项目根目录）
java -cp out Kiosk
```

若使用 IDE（IntelliJ IDEA / Eclipse 等）：

1. 将 `src` 标记为源码目录  
2. 以项目根目录为工作目录运行 `Kiosk.main`  
3. 运行测试时将 JUnit 4 加入 classpath  

### 运行测试

```bash
# 示例：classpath 中需包含 JUnit 4
javac -cp junit-4.13.2.jar:hamcrest-core-1.3.jar -d out src/*.java
java -cp out:junit-4.13.2.jar:hamcrest-core-1.3.jar org.junit.runner.JUnitCore KioskControllerTest
```

## 使用说明

1. 启动后进入欢迎页，点击 **Buy** 购票，或 **Report** 查看报表。  
2. 选择影片 → 选择影厅与时间（已过开场时间的场次不显示）。  
3. 选择票型并点选座位；学生票会弹出学号输入框。  
4. 确认订单后完成支付/出票流程，可打印票据。  

## 票型与颜色

| 票型 | 折扣 | 选中颜色 |
|------|------|----------|
| Adult（成人） | 无 | 黄 |
| Child（儿童） | 50% | 红 |
| Senior（老人） | 20% | 蓝 |
| Student（学生） | 15% | 粉 |

## 数据格式

`films.xml` 中每部影片大致结构如下：

```xml
<film>
    <name>LA LA LAND</name>
    <imageUrl>images/la-la-land.jpg</imageUrl>
    <length>128</length>
    <price>16.0</price>
    <screening>2/2017-06-04-10-30</screening>
    <!-- 格式：影厅编号/yyyy-MM-dd-HH-mm -->
</film>
```

## 许可证

课程作业项目，仅供学习参考。
