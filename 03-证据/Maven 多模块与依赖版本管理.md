---
类型: 证据
来源类型: 代码
项目: [[浣熊say IoT 后端项目]]
相关问题:
  - [[这个项目整体架构是怎么设计的]]
  - [[为什么采用 Maven 多模块和 BOM 依赖管理]]
  - [[这个项目目前有哪些工程风险和改进点]]
标签:
  - 证据
---

# Maven 多模块与依赖版本管理

## 证明什么

这份证据证明项目采用了 Maven 聚合工程 + BOM 的组织方式，并且明确拆分了公共能力、系统基础能力和业务模块。同时也能证明当前存在 Spring Boot 版本配置不一致的工程风险。

## 来源

- 根聚合工程：`pom.xml`
- BOM：`hxsay-iot-dependencies/pom.xml`
- 系统模块聚合：`hxsay-iot-system/pom.xml`
- 系统业务模块：`hxsay-iot-system/hxsay-iot-system-biz/pom.xml`
- 教育模块聚合：`hxsay-edu/pom.xml`
- 教育业务模块：`hxsay-edu/hxsay-edu-biz/pom.xml`

## 关键细节

- 根工程聚合了 4 个模块：`hxsay-iot-dependencies`、`hxsay-iot-system`、`hxsay-iot-common`、`hxsay-edu`。
- 根工程通过 `dependencyManagement` 导入 `hxsay-iot-dependencies` 作为 BOM。
- BOM 统一管理了 `spring-boot-starter-web`、`spring-cloud-starter-alibaba-*`、`mybatis-plus-*`、`mysql-connector-java`、`druid-spring-boot-starter`、`springdoc-openapi-starter-webmvc-ui` 等依赖版本。
- `hxsay-iot-system/pom.xml` 明确说明 system 模块用于承载用户、部门、权限、数据字典等通用业务。
- `hxsay-iot-system` 与 `hxsay-edu` 都再拆成 `api` 和 `biz`，说明作者在为后续横向扩展做结构预留。
- 风险点：根 `pom.xml` 中是 `spring.boot.version=2.7.14`，而 BOM 里是 `spring-boot.version=3.0.2`，属性名与版本都不一致。

## 可复用的谈资

- 多模块不是为了“看起来整齐”，而是为了依赖治理、边界清晰和未来扩展。
- BOM 的核心价值是版本统一，子模块只表达“我要什么依赖”，不表达“我要哪个版本”。
- 在面试中可以主动补一句：这类结构在新增 IoT 设备、产品、规则引擎模块时收益会更大，但前提是版本治理必须收口，否则多模块会放大兼容性问题。
