# PlanCheckBox
You give plans, it will show the detail + daily checkbox. Plus, it shows where you are. 

## 程序与数据是分开的

- 网页版和桌面版都只是程序，本身不带题库和勾选进度。
- 题库和进度放在单独的**数据仓库**里：
  - `banks/`：题库 JSON（`*_checkbox_use.json`）
  - `pages/`：计划页 HTML
  - `progress/`：勾选进度（`*_progress.json`）
- 程序不会去网上取数据，只读你本地这份数据文件夹：
  - 网页版：点「关联目录」，选到数据根那一层（能看到 `banks`、`pages`、`progress` 的目录）。
  - 桌面版：自动探测数据根，探测不到时可以手动指定。
- 换机器同步时，先 `git pull` 数据仓库，再让程序读取本地这份数据。
- 数据仓库：https://github.com/YuwenHu/PlanCheckBox_data

