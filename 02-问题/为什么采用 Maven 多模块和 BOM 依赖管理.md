---
类型: 问题
项目: [[浣熊say IoT 后端项目]]
主题: 工程化与依赖治理
信心度: 中
弱点: 当前仓库存在 Spring Boot 版本不一致风险
下次复习:
证据:
  - [[Maven 多模块与依赖版本管理]]
概念:
  - [[Maven 多模块边界]]
标签:
  - 问题
---

# 为什么采用 Maven 多模块和 BOM 依赖管理

## 面试意图

面试官想判断你是否理解多模块不是“目录拆分”，而是为了明确依赖边界、版本治理、复用和构建发布。

## 简短回答

多模块用于把依赖管理、公共能力、系统基础能力和业务能力拆开；BOM 用于集中管理第三方依赖版本，让业务模块只声明依赖而不重复写版本。这样能减少版本漂移，也便于未来新增 IoT 业务模块。但当前仓库里根 POM 和 BOM 对 Spring Boot 版本的命名与取值存在不一致，需要治理。

## 详细回答

- 根工程 `HxSayIot` 以 `pom` 打包，聚合 `hxsay-iot-dependencies`、`hxsay-iot-common`、`hxsay-iot-system`、`hxsay-edu`。
- `hxsay-iot-dependencies` 是 BOM，集中声明 Spring Boot、Spring Cloud Alibaba、MyBatis-Plus、Druid、MySQL、Springdoc 等版本。
- 子模块如 `hxsay-iot-system-biz` 和 `hxsay-edu-biz` 声明依赖时大多不写版本，版本由 BOM 统一接管。
- `hxsay-iot-common` 被业务模块依赖，承担公共实体、响应、错误码、异常、枚举等复用能力。
- 多模块拆分的价值在于后续新增 IoT 设备、产品、规则引擎、告警等模块时，可以沿用同一套公共能力和依赖版本。
- 当前风险是根 `pom.xml` 的 `spring.boot.version` 是 2.7.14，而 BOM 中 `spring-boot.version` 是 3.0.2，并且属性名不完全一致，容易让构建和运行预期混乱。

## 追问

- BOM 和 parent POM 的区别是什么？
- 多模块会不会导致构建变慢？
- 公共模块应该放 DTO 还是只放基础设施？
- 如果两个业务模块需要不同 Spring Boot 版本怎么办？

## 所需证据

- [[Maven 多模块与依赖版本管理]]
- [[Maven 多模块边界]]
- 根 `pom.xml`
- `hxsay-iot-dependencies/pom.xml`
- `hxsay-iot-system/hxsay-iot-system-biz/pom.xml`
- `hxsay-edu/hxsay-edu-biz/pom.xml`

## 下次更好的回答

可以用“版本治理 + 代码复用 + 模块边界 + 未来扩展”四点作答，并主动指出版本不一致是当前工程治理的改进项，体现审阅能力。
