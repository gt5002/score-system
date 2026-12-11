# 学生成绩管理系统（openGauss + Spring Boot + Docker）

## 一、环境要求

- Docker 20.10+、Docker Compose v2
- 端口：80（前端）、8080（后端）、26000/5432（数据库）

## 二、快速部署

```bash
docker compose up -d --build
```

首次启动会自动创建数据库、表并插入测试数据。

浏览器访问：http://localhost

## 三、本地开发（不使用 Docker）

1. openGauss 中执行 `sql/init.sql`。
2. 修改 `backend/src/main/resources/application.yml` 中的数据库地址、账号密码。
3. 启动后端：

```bash
cd backend
mvn spring-boot:run
```

4. 直接用浏览器打开 `frontend/index.html`，或用 Nginx 托管。

## 四、接口

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| GET | /api/scores | 成绩列表，可按 stuId、courseId 过滤 |
| POST | /api/scores | 新增成绩 |
| PUT | /api/scores | 修改成绩 |
| DELETE | /api/scores/{id} | 删除成绩 |
| GET | /api/scores/stats | 按课程统计平均分、最高分、最低分、挂科数 |

## 五、目录

```
web-score/
├── sql/init.sql
├── backend/            Spring Boot 后端
├── frontend/           静态页面 + Nginx
├── docker-compose.yml
└── README.md
```
