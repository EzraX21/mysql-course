# mysql-course

[![License](https://img.shields.io/badge/license-MIT%2BCC--BY--SA%204.0-blue.svg)](LICENSE)

GeekHour《一小时 MySQL 入门课程》的配套数据：课程里用到的 SQL 语句和数据文件。

_Read this in other languages: [English](README.en-US.md)_

## 课程链接

- [YouTube](https://youtu.be/nZlH5in_660)
- [B站](https://www.bilibili.com/video/BV1AX4y147tA/)

## 📁 数据文件

| 文件 | 内容 |
| --- | --- |
| `data/game.sql` | 课程主线示例：三国题材游戏武将数据 |
| `data/city_data.sql` | 中国省市区三级联动数据，含经纬度与身份证前六位 |
| `data/company.sql` | MySQL 官方示例：公司员工数据 |
| `data/sakila.sql` | MySQL 官方示例：电影租赁数据（约 9 MB） |
| `data/shop.sql` | 简单电商数据：商品、订单、用户 |
| `data/sale.sql` | 销售数据 |
| `data/world.sql` | MySQL 官方示例：世界国家与城市 |

## 📦 导入方法

装好 MySQL 后，先建库，再用命令行导入：

```bash
# 1. 建库（也可以进 mysql 里执行 CREATE DATABASE game;）
mysql -u root -p -e "CREATE DATABASE IF NOT EXISTS game;"

# 2. 导入（-p 后面会提示输密码）
mysql -u root -p game < data/game.sql
```

导入别的数据集同理，把文件名换掉即可，例如：

```bash
mysql -u root -p -e "CREATE DATABASE IF NOT EXISTS shop;"
mysql -u root -p shop < data/shop.sql
```

导入后可以进 `mysql` 确认：

```sql
SHOW DATABASES;
USE game;
SHOW TABLES;
```

![导入示例](./img/mysql-import.png)
![数据库示例](./img/database-snip.png)

## 示例

![三国数据示例](./img/sango.png)

## 📄 许可证

见 [LICENSE](LICENSE)。
