---
name: springboot-backend-dev
description: >-
  Spring Boot 3 + MyBatis-Plus 后端个人开发习惯与三层架构工作流。
  在初始化 Spring Boot 后端项目、新增业务模块（CRUD/分页/校验）或重构后端代码时使用。
---

# Spring Boot 3 后端开发工作流

开发前先阅读项目根目录的 `AGENTS.md`，并直接参照现有 `User` 模块（`UserController` → `UserService` / `UserServiceImpl` → `UserConverter` → `User` / `UserMapper`）的写法保持一致。

## 场景 A：基于模板初始化新项目

1. 确认新项目的 `groupId`（基础包名）、`artifactId`（服务名）、数据库名与端口。
2. 将 `com.starter` 替换为新基础包名，同步更新启动类 `@MapperScan`、`pom.xml`、`application.yml` 与 `schema.sql`。
3. 保留 `common/`、`config/` 与 `sys_user` 示例作为基准，再开始新增业务模块。

## 场景 B：新增一个业务模块（按顺序创建）

1. **建表**：在 `resources/sql/schema.sql` 追加建表语句（`utf8mb4_unicode_ci`，必含 `id`、`create_time`、`update_time`、`deleted`）。
2. **错误码**：在 `common/result/ResultCode.java` 按模块千位分段追加业务错误码。
3. **Entity + Mapper**：
   - `entity/Xxx.java`：`@Data`、`@TableName`、`@TableId(type = IdType.AUTO)`、`@TableLogic private Integer deleted`。
   - `mapper/XxxMapper.java`：`extends BaseMapper<Xxx>`。
4. **DTO + VO + Converter**：
   - `dto/XxxCreateDTO.java`、`XxxUpdateDTO.java`、`XxxQueryDTO.java`（含中文 Jakarta Validation 注解）。
   - `vo/XxxVO.java`（不暴露敏感字段）。
   - `converter/XxxConverter.java`（`public final class`，静态 `toEntity` / `toVO` 显式映射）。
5. **Service + ServiceImpl**：
   - 接口与实现分离，构造器注入 `@RequiredArgsConstructor`。
   - 写操作加 `@Transactional(rollbackFor = Exception.class)`。
   - 严格按「`LambdaQueryWrapper` 业务校验抛 `BusinessException` → `XxxConverter` 转换并设时间 → `XxxMapper` 持久化 → 返回 ID 或 VO」四步编写。
6. **Controller**：
   - `@RestController` + `@RequestMapping("/api/<resources>")` + `@RequiredArgsConstructor`。
   - 只接 DTO/路径参数并调用 Service，统一返回 `Result.success(...)`。
7. **测试与验证**：编写核心 Service 单元测试，执行 `mvn test` 确保编译和测试全部通过。

## 收尾自检

- Controller 无业务逻辑、不调 Mapper、不返回 Entity。
- 无字段 `@Autowired`，全部使用 `private final` + `@RequiredArgsConstructor`。
- 分页接口已限制 `pageSize <= 100` 并返回 `PageResult.of(page, records)`。
- `mvn test` 全部通过。
