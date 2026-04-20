---
类型: 证据
来源类型: 代码
项目: [[浣熊say IoT 后端项目]]
相关问题:
  - [[系统模块和教育模块的边界怎么划分]]
  - [[用户角色部门菜单这些基础权限能力怎么落地]]
  - [[字典类型和字典数据为什么要拆成两层]]
标签:
  - 证据
---

# 系统管理 CRUD 与校验流程

## 证明什么

这份证据证明 `system` 模块已经不是空壳，它包含了用户、角色、部门、菜单、字典等基础管理能力，并在 Service 层实现了不少业务校验，而不是纯粹靠 MyBatis-Plus 自动 CRUD。

## 来源

- 用户服务：`hxsay-iot-system/hxsay-iot-system-biz/src/main/java/com/hxsay/module/system/user/service/impl/UserServiceImpl.java`
- 角色服务：`hxsay-iot-system/hxsay-iot-system-biz/src/main/java/com/hxsay/module/system/role/service/impl/SystemRoleServiceImpl.java`
- 部门服务：`hxsay-iot-system/hxsay-iot-system-biz/src/main/java/com/hxsay/module/system/dept/service/SystemDeptServiceImpl.java`
- 菜单服务：`hxsay-iot-system/hxsay-iot-system-biz/src/main/java/com/hxsay/module/system/menu/service/impl/SystemMenuServiceImpl.java`
- 字典服务：`hxsay-iot-system/hxsay-iot-system-biz/src/main/java/com/hxsay/module/system/dict/service/impl/SystemDictTypeServiceImpl.java`
- 字典数据服务：`hxsay-iot-system/hxsay-iot-system-biz/src/main/java/com/hxsay/module/system/dict/service/impl/SystemDictDataServiceImpl.java`

## 关键细节

- 用户创建会把 DTO 拷贝成实体并插入数据库，但用户唯一性、岗位/部门关联仍是 TODO，说明能力在建设中。
- 用户删除前会校验用户存在，再删除用户，并预留删除用户关联数据的逻辑。
- 角色创建前会校验角色名、角色编码唯一，并禁止使用超级管理员编码；创建时默认设置启用状态和全部数据范围。
- 部门创建前会补默认父部门、校验父部门存在、校验部门名称唯一；删除前会检查是否存在子部门。
- 菜单创建与更新时会校验父菜单和自引用问题；删除时会检查是否存在子菜单。
- 字典类型会校验名字和类型唯一；字典数据会校验所属字典类型存在且启用，并校验同一类型下 value 唯一。

## 可复用的谈资

- 可以把这套代码讲成“后台基础管理模型”的模板：实体建模 + Controller 入参 + Service 业务校验 + Mapper 落库。
- 也可以拿来讲“CRUD 不等于无脑透传数据库”，真正体现业务价值的是 Service 层约束，例如唯一性、父子关系和状态校验。
- 还可以诚实地指出 TODO，体现你能区分“已具备能力”和“预留扩展点”。
