<div align="center">

<img src="docs/assets/banner.svg" alt="校园班牌" width="100%">

<br>

**教室一体机上的电子班牌** —— 课表、通知、天气与班级信息一屏呈现，后台统一管理，全校教室同步更新。

[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.2-6DB33F?style=flat-square&logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![Vue](https://img.shields.io/badge/Vue-3-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white)](https://vuejs.org/)
[![Android](https://img.shields.io/badge/Android-Kotlin%20%2F%20Compose-3DDC84?style=flat-square&logo=android&logoColor=white)](https://developer.android.com/)
[![Stars](https://img.shields.io/github/stars/MUXIIDEA/-Academicachievements?style=flat-square&color=f5c518)](https://github.com/MUXIIDEA/-Academicachievements/stargazers)

[功能](#功能) · [系统架构](#系统架构) · [快速开始](#快速开始) · [项目结构](#项目结构) · [项目文档](校园班牌系统项目文档.md)

</div>

---

## 功能

| | |
|---|---|
| **班牌展示**<br>实时日期时间、天气、教室与班级信息；今日课表一目了然，当前 / 下节课程自动高亮，通知公告滚动播出。 | **教务管理**<br>班级、教室、课表、通知公告统一维护，改一次、全校班牌同步生效。 |
| **用户管理**<br>分页查询、新增 / 修改 / 删除、密码重置、启用 / 禁用、角色分配。 | **接口齐全**<br>班牌数据、今日 / 当前 / 下节课表、通知列表均有 REST 接口，并附 OpenAPI 文档。 |

## 系统架构

```mermaid
flowchart LR
    subgraph 展示端
        APP["Android 一体机<br/>Kotlin / Jetpack Compose"]
    end
    subgraph 管理端
        WEB["管理后台<br/>Vue 3 / Element Plus"]
    end
    APP --> API["后端服务<br/>Spring Boot 3.2"]
    WEB --> API
    API --> DB[("MySQL 8 / H2")]
```

| 层 | 技术 |
|---|---|
| 后端 | Spring Boot 3.2（Java 17）、MyBatis Plus、Spring Security + JWT、SpringDoc OpenAPI、Hutool、EasyExcel |
| 管理后台 | Vue 3.4、Vite 5、Element Plus、Pinia、Vue Router、Axios |
| Android 端 | Kotlin、Jetpack Compose（MVVM）、Retrofit、Coil、DataStore |

## 快速开始

### 后端服务

1. 准备 MySQL 8（开发环境也可用 H2），在 `backend/src/main/resources/application.yml` 里配置数据源。
2. 初始化数据库：`mysql -u root -p < backend/src/main/resources/db/init.sql`
3. 启动：

```bash
cd backend
mvn spring-boot:run
```

启动后 API 在 `http://localhost:8080/api`，接口文档在 `http://localhost:8080/api/swagger-ui.html`。

### 管理后台

```bash
cd backend/admin-web
npm install
npm run dev
```

访问 `http://localhost:3000`。初始管理员账号见初始化脚本，**上线前务必修改默认口令并配置自己的 JWT 密钥**。

### Android 展示端

1. 把 App 里的 API 地址改成你的后端服务器地址。
2. 用 Android Studio 打开项目，编译安装到教室一体机（minSdk 24 / targetSdk 34）。

生产部署时前端执行 `npm run build` 后将 `dist` 交给 Nginx，后端数据源与 JWT 密钥改用环境变量注入，并启用 HTTPS。更完整的说明见 [校园班牌系统项目文档.md](校园班牌系统项目文档.md)。

## 项目结构

```
backend/                  后端服务（Spring Boot）
  src/main/java/com/school/classboard/
    controller/           接口层
    service/              服务层
    mapper/               数据访问（MyBatis Plus）
    entity/ dto/ config/ common/
  src/main/resources/     application.yml、db/init.sql
  admin-web/              管理后台（Vue 3 + Vite）
app/                      Android 一体机端（Kotlin + Compose）
  src/main/java/com/bugmuxi/academicachievements/
    data/                 API、模型、仓库
    ui/                   组件、页面、ViewModel
    receiver/             广播接收器
校园班牌系统项目文档.md      完整项目文档
```

## 参与贡献

欢迎 Issue 与 PR，约定见 [CONTRIBUTING.md](CONTRIBUTING.md)。

## 许可证

本项目仅供学习和研究使用。
