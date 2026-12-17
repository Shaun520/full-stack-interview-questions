# 2026 Java 面试 · Spring Boot 精选 20 道高频题

> 内容整理自 B 站视频《2026Java面试【Springboot】精选20道高频题，花1天时间让自己轻松拿捏面试，斩获offer！》（BV1dcGC6yE7P），文字与结构参考视频中讲师逐题讲解的文档画面，代码与配置示例按讲解要点补全。
>
> 每道题的答法统一为：**下定义 → 分点展开 → 收尾总结**，面试时按这个骨架展开，逻辑最不容易乱。

---

## 目录

1. [什么是 SpringBoot？核心优势是什么？和传统 Spring 框架相比有哪些区别](#01)
2. [SpringBoot 的核心注解是什么？各注解的作用分别是什么](#02)
3. [简述 SpringBoot 的自动配置原理，@EnableAutoConfiguration 的作用](#03)
4. [SpringBoot 的 starter 机制是什么？常用 starter 包含哪些核心依赖](#04)
5. [SpringBoot 的父依赖 spring-boot-starter-parent 有什么作用？不用父依赖怎么配置](#05)
6. [如何在 SpringBoot 中读取自定义配置文件](#06)
7. [@ConfigurationProperties 和 @Value 的区别是什么？分别适用于什么场景](#07)
8. [SpringBoot 启动时会扫描哪些包下的注解？如何自定义扫描包路径](#08)
9. [SpringBoot 支持哪些日志框架？默认是哪个？如何配置日志级别和输出格式](#09)
10. [SpringBoot 自动配置的实现流程（从启动到自动配置生效的关键步骤）](#10)
11. [SpringFactoriesLoader 的作用是什么？在自动配置中扮演什么角色](#11)
12. [SpringBoot 中 Bean 的加载顺序如何控制？有哪些方式](#12)
13. [SpringBoot 的内置容器有哪些？默认用哪个？如何切换](#13)
14. [如何自定义 Starter？编写步骤是什么](#14)
15. [ApplicationContext 初始化过程和传统 Spring 有什么不同](#15)
16. [@SpringBootApplication 注解包含哪些子注解？各自的作用](#16)
17. [如何实现 Bean 的延迟加载？@Lazy 的使用场景](#17)
18. [Actuator 是什么？能提供哪些监控指标？如何开启和自定义端点](#18)
19. [如何实现全局异常处理？@ControllerAdvice 和 @ExceptionHandler 的使用](#19)
20. [SpringBoot 整合 MyBatis 的步骤？如何配置多数据源](#20)

---

<a id="01"></a>

## 01、什么是 SpringBoot？它的核心优势是什么？和传统 Spring 框架相比有哪些区别？

### 一、什么是 SpringBoot

SpringBoot 是由 Pivotal 团队基于 Spring 框架开发的**轻量级、约定大于配置**的**快速开发**框架，它的核心目标是**简化 Spring 应用的搭建、开发、部署和运维流程**。

简单来说，SpringBoot 就像 Spring 框架的"懒人版"——它封装了大量 Spring 的底层细节，通过**自动配置、起步依赖（Starter）**等机制，让开发者无需手动编写繁琐的 XML 配置或大量 Java 配置类，就能快速搭建一个可独立运行、生产级别的 Spring 应用（可直接打包为 jar 包运行，内置 Web 容器）。

### 二、SpringBoot 的核心优势

1. **快速开发（开箱即用）**：无需手动配置 Spring 核心组件（IOC 容器、AOP、MVC），引入对应 Starter 依赖（如 `spring-boot-starter-web`）后，框架会自动完成核心组件的初始化和配置，极大缩短项目搭建时间。
2. **约定大于配置**：框架内置了大量默认约定（默认端口 8080、默认配置文件 `application.properties/yml`、默认包扫描规则），开发者只需遵循约定即可，无需编写冗余配置；仅在"约定不满足需求"时做少量自定义配置。
3. **内置嵌入式容器**：内置 Tomcat（默认）、Jetty、Undertow 等 Web 容器，无需手动部署到外部容器，项目可直接打包为可执行 jar 包，通过 `java -jar` 启动，简化部署和运维。
4. **起步依赖（Starter）**：把常用功能的依赖整合为一个 Starter（如 `spring-boot-starter-web` 整合了 Spring MVC、Tomcat、Jackson 等 Web 开发核心依赖），开发者只需引入一个 Starter，无需手动管理依赖版本和依赖冲突。
5. **简化监控与运维**：内置 Actuator 组件，可快速实现应用健康检查、指标监控、日志管理等运维功能，无需额外开发；支持与 Spring Cloud 无缝集成，适配微服务架构。
6. **无代码生成、无 XML 配置**：完全基于注解驱动，无需生成额外代码，也无需编写 XML 配置文件，配置方式更简洁、易维护。

### 三、SpringBoot 与传统 Spring 框架的核心区别

| 维度 | 传统 Spring 框架 | SpringBoot |
| --- | --- | --- |
| 配置方式 | 以 XML 配置为主，需手动编写大量配置（IOC、MVC、事务） | 注解驱动 + 自动配置，仅需少量自定义配置，无 XML |
| 依赖管理 | 需手动引入所有依赖，手动解决版本冲突 | 起步依赖（Starter）整合依赖，自动管理版本，减少冲突 |
| 容器部署 | 需打包为 war 包，部署到外部 Web 容器（如 Tomcat） | 内置嵌入式容器，可打包为 jar 包独立运行，也可兼容 war 包 |
| 开发效率 | 项目搭建和配置繁琐，开发周期长 | 开箱即用，快速搭建项目，开发效率大幅提升 |
| 运维成本 | 无内置监控组件，需手动开发运维功能 | 内置 Actuator，一键实现监控、健康检查等 |
| 微服务适配 | 需手动整合第三方组件，适配微服务成本高 | 与 Spring Cloud 无缝集成，天然适配微服务架构 |
| 启动方式 | 需依赖外部容器或手动启动 ApplicationContext | 直接通过 main 方法启动，内置启动器自动初始化上下文 |

### 总结

1. SpringBoot 不是对 Spring 的替代，而是 Spring 框架的增强和封装，核心是通过"约定大于配置"和"自动配置"简化 Spring 应用开发；
2. 核心优势集中在**提效（快速开发）、降本（简化配置/运维）、适配（微服务/独立部署）**三个维度；
3. 与传统 Spring 的核心差异在于配置方式、依赖管理、部署形式，本质是 SpringBoot 通过封装减少了开发者的"重复工作"，让关注点回归业务逻辑。

---

<a id="02"></a>

## 02、SpringBoot 的核心注解是什么？各注解的作用分别是什么？

### 一、SpringBoot 最核心的注解：@SpringBootApplication

这是 SpringBoot 项目的入口注解，几乎所有 SpringBoot 项目的启动类上都会标注这个注解，它本质是一个**组合注解**，由三个核心注解组合而成，目的是简化配置。

```java
// SpringBoot 启动类示例
@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```

它的底层源码简化后如下（核心部分）：

```java
@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
@Documented
@Inherited
@SpringBootConfiguration        // 以下三个是核心组成注解
@EnableAutoConfiguration
@ComponentScan(excludeFilters = { ... })
public @interface SpringBootApplication {
    // 可选配置：排除特定自动配置类
    Class<?>[] exclude() default {};
    // 可选配置：指定扫描包路径
    String[] scanBasePackages() default {};
}
```

**三个组成注解的作用**

| 注解 | 核心作用 |
| --- | --- |
| @SpringBootConfiguration | 本质是 `@Configuration` 的升级版，标识当前类是配置类，可定义 Bean（替代 XML 配置） |
| @EnableAutoConfiguration | SpringBoot 自动配置的核心：根据项目依赖（如引入 spring-boot-starter-web）自动加载对应的配置（如 Tomcat、MVC 配置），无需手动配置 |
| @ComponentScan | 扫描 `@Component`、`@Service`、`@Repository`、`@Controller` 等注解，将这些类注册为 Spring Bean；默认扫描当前类所在包及子包 |

### 二、常用核心组合注解（按场景划分）

除了入口注解，SpringBoot 还提供了针对不同场景的组合注解，简化特定领域的配置：

**1. Web 开发核心注解**

- **@RestController**：组合注解（`@Controller` + `@ResponseBody`），标识当前类是 RESTful 风格的控制器，方法返回值自动转为 JSON。

```java
@RestController
@RequestMapping("/user")
public class UserController {

    @GetMapping("/{id}")
    public User getUserById(@PathVariable Long id) {
        // 返回值会自动转为 JSON
        return userService.getById(id);
    }
}
```

- **@Controller**：标识类为 Spring MVC 的控制器，处理 HTTP 请求；
- **@ResponseBody**：将方法返回值直接转换为 JSON/XML 等格式响应给客户端（无需视图解析器）；
- **@RequestMapping（及衍生注解）**：映射 HTTP 请求到控制器方法；
  - `@GetMapping`：简化 `@RequestMapping(method = RequestMethod.GET)`，处理 GET 请求；
  - `@PostMapping`：处理 POST 请求；
  - `@PutMapping` / `@DeleteMapping`：对应 PUT / DELETE 请求。

**2. 配置与 Bean 管理注解**

- **@Configuration**：标识类为配置类，替代传统 XML 配置文件，类中可通过 `@Bean` 定义 Bean；
- **@Bean**：标注在方法上，将方法返回值注册为 Spring 容器中的 Bean，默认名称为方法名（可通过 name 属性自定义）；
- **@Component（及衍生注解）**：标识类为 Spring 组件，被 `@ComponentScan` 扫描后注册为 Bean；
  - `@Service`：标注业务逻辑层；
  - `@Repository`：标注数据访问层（DAO/Mapper）类，可自动转换持久层异常；
  - `@Controller`：标注 MVC 控制器类；
  - `@Component`：通用注解，适用于不属于以上三层的组件。
- **@Autowired**：按类型自动注入依赖（可配合 `@Qualifier` 按名称注入）；
- **@Value**：读取配置文件中的值并注入到字段/方法参数；
- **@ConfigurationProperties**：批量绑定配置文件中的属性到 Java 类（比 `@Value` 更适合批量配置）。

**3. 条件化配置注解**

- **@Conditional（及衍生注解）**：条件化创建 Bean，只有满足指定条件时才会注册 Bean 到容器（SpringBoot 大量使用此注解实现自动配置）；
  - `@ConditionalOnClass`：当类路径中存在指定类时生效；
  - `@ConditionalOnMissingBean`：当容器中不存在指定 Bean 时生效；
  - `@ConditionalOnProperty`：当配置文件中存在指定属性且值匹配时生效。

**4. @EnableAutoConfiguration（单独使用场景）**

若不使用 `@SpringBootApplication`，可单独标注此注解开启自动配置（但通常无需这么做）。

### 总结

SpringBoot 核心注解可归纳为三类：

1. **入口核心**：`@SpringBootApplication` 是组合注解，整合了配置类（`@SpringBootConfiguration`）、自动配置（`@EnableAutoConfiguration`）、组件扫描（`@ComponentScan`），是项目启动的核心；
2. **场景化组合注解**：如 `@RestController`（REST 开发）、`@GetMapping`（请求映射），简化特定场景的配置；
3. **配置与 Bean 管理**：`@Configuration` / `@Bean` 定义 Bean，`@Autowired` / `@Value` 注入依赖，`@ConfigurationProperties` 批量绑定配置，是 SpringBoot 依赖注入和配置管理的基础。

这些注解的核心设计思想是"约定大于配置"，通过注解简化传统 Spring 的 XML 配置和手动 Bean 注册，让开发者聚焦业务逻辑。

---

<a id="03"></a>

## 03、简述 SpringBoot 的自动配置原理，@EnableAutoConfiguration 注解的作用是什么？

### 一、SpringBoot 自动配置的核心原理

SpringBoot 的自动配置本质是基于"约定大于配置"的思想，通过「类路径扫描 + 条件化配置 + 自动配置类」三大核心机制，根据项目依赖自动装配所需的 Bean 和配置，无需手动编写 XML 或大量配置类。

**核心原理拆解（5 个环节）**

1. **前提：自动配置类的存在**
   SpringBoot 内置了大量 `XXXAutoConfiguration` 类（如 `DataSourceAutoConfiguration`），这些类位于 `spring-boot-autoconfigure` 包中，每个自动配置类对应一个场景（Web、数据源、缓存等），里面定义了该场景所需的 Bean 和默认配置。

2. **触发：@EnableAutoConfiguration 注解的激活**
   当启动类标注 `@SpringBootApplication`（内含 `@EnableAutoConfiguration`）时，会触发自动配置流程，核心是通过 `SpringFactoriesLoader` 加载自动配置类。

3. **加载：读取 AutoConfiguration.imports 文件**
   SpringBoot 会读取类路径下 `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` 文件（SpringBoot 2.7+ 版本，旧版本是 `META-INF/spring.factories`），该文件中列出了所有内置的自动配置类全限定名，`SpringFactoriesLoader` 会加载这些类到容器中。

4. **过滤：条件化配置（@Conditional 衍生注解）**
   加载的自动配置类并非全部生效，而是通过 `@Conditional` 系列注解做条件判断：
   - 只有满足条件（如类路径存在对应依赖、容器中无自定义 Bean 等），自动配置类才会生效；
   - 例如 `WebMvcAutoConfiguration` 上标注了 `@ConditionalOnClass({ Servlet.class, DispatcherServlet.class, WebMvcConfigurer.class })`，只有项目是 Web 应用且存在相关类时该配置类才生效。

5. **优先级：用户配置 > 自动配置**
   SpringBoot 保证「用户自定义的配置（自定义 `@Configuration` 类、自定义 Bean）优先级高于自动配置」：
   - 若用户手动注册了某个 Bean（如自定义 DataSource），自动配置类中对应的 Bean 会失效；
   - 可通过 `@ConditionalOnMissingBean` 注解实现这一逻辑（容器中无该 Bean 时，自动配置才生效）。

### 二、原理核心流程

```
@SpringBootApplication 启动
        ↓
@EnableAutoConfiguration 激活
        ↓
SpringFactoriesLoader 加载 AutoConfiguration.imports
        ↓
获取所有 XXXAutoConfiguration 类
        ↓
@Conditional 条件判断
   ├─ 满足条件 → 自动配置类生效，注册 Bean / 配置
   │        ↓
   │   用户自定义配置覆盖默认配置
   └─ 不满足条件 → 自动配置类失效
```

### 三、@EnableAutoConfiguration 注解的核心作用

`@EnableAutoConfiguration` 是 SpringBoot 自动配置的开关注解，也是自动配置流程的核心入口，其作用可总结为以下三点：

**1. 核心作用：激活自动配置机制**

该注解的核心功能是启用 SpringBoot 的自动配置功能，告诉 Spring 容器：「去加载并尝试应用所有符合条件的自动配置类」，是连接启动类和自动配置体系的关键。

**2. 底层实现：借助 ImportSelector 接口**

`@EnableAutoConfiguration` 注解本身标注了 `@Import(AutoConfigurationImportSelector.class)`，核心逻辑在 `AutoConfigurationImportSelector` 类中：

- `AutoConfigurationImportSelector` 实现了 `DeferredImportSelector` 接口，重写 `selectImports()` 方法；
- 该方法通过 `SpringFactoriesLoader` 读取 `AutoConfiguration.imports` 文件，返回所有自动配置类的全限定名，让 Spring 容器加载这些类。

**3. 扩展能力：自定义排除自动配置类**

`@EnableAutoConfiguration` 提供了两个属性，允许手动排除不需要的自动配置类：

- `exclude`：直接指定要排除的自动配置类（如 `exclude = DataSourceAutoConfiguration.class`）；
- `excludeName`：通过类名全限定字符串排除（适用于类未引入的场景）。

```java
@SpringBootApplication(exclude = DataSourceAutoConfiguration.class)   // 等价于 @EnableAutoConfiguration 的 exclude
public class DemoApplication { ... }
```

### 四、面试延伸点

1. **自动配置的优先级**：自动配置类 < 自定义配置类 < 外部配置文件（application.yml/properties），保证用户能灵活覆盖默认配置；
2. **如何关闭自动配置**：
   - 方式 1：通过 `@SpringBootApplication(exclude = XXXAutoConfiguration.class)` 排除指定类；
   - 方式 2：配置文件中添加 `spring.autoconfigure.exclude=com.example.XXXAutoConfiguration`；
3. **核心设计思想**："有什么依赖就配什么，用户配了就用用户的"。

### 总结

1. **自动配置核心原理**：SpringBoot 通过 SpringFactoriesLoader 加载内置的自动配置类，结合 `@Conditional` 条件注解判断是否生效，最终根据项目依赖自动装配 Bean，且用户配置优先级高于自动配置；
2. **@EnableAutoConfiguration 注解作用**：
   - 是自动配置的开关，激活 SpringBoot 自动配置流程；
   - 通过 AutoConfigurationImportSelector 加载所有候选自动配置类；
   - 支持通过 exclude 属性手动排除不需要的自动配置类，保证配置灵活性；
3. **核心关键词**：约定大于配置、条件化装配、用户优先。

---

<a id="04"></a>

## 04、SpringBoot 的 starter 机制是什么？举例说明常用的 starter 包含哪些核心依赖？

### 一、SpringBoot 的 Starter 机制是什么

Starter 机制是 SpringBoot "约定优于配置"核心思想的重要体现，**本质上是一种依赖包的整合方案**：把某个功能所需的全部依赖 + 自动配置类打包成一个"一站式整合包"，开发者引入一个 Starter 即可快速启用对应功能，无需手动逐个引入零散依赖，也无需编写大量 XML/Java 配置。

**1. 核心作用**

- **简化依赖管理**：避免手动引入依赖时的版本冲突、依赖缺失问题（SpringBoot 已内置版本仲裁）；
- **自动配置**：Starter 内置了自动配置类，会根据类路径下的依赖自动初始化相关 Bean（如引入 web starter 就自动配置好 DispatcherServlet、视图解析器等）；
- **降低学习成本**：开发者无需记忆某个功能需要哪些依赖，只需记住 Starter 名称即可。

**2. 底层原理**

- Starter 的 `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` 文件会声明自动配置类；
- SpringBoot 启动时会扫描这些自动配置类，结合 `@Conditional` 条件注解（如 `@ConditionalOnClass`、`@ConditionalOnMissingBean`）判断是否需要初始化对应的 Bean；
- 通过 `spring-boot-starter-parent` 统一管理所有依赖的版本，避免版本冲突。

### 二、常用 Starter 示例及核心依赖

**1. 核心示例：spring-boot-starter-web**

`spring-boot-starter-web` 是开发 Web 应用（RESTful 接口、MVC）最常用的 Starter，它整合了 Web 开发所需的核心依赖和自动配置，其核心依赖如下（SpringBoot 2.x/3.x 通用）：

| 依赖名称 | 核心作用 |
| --- | --- |
| spring-boot-starter | 基础 Starter，包含 Spring 核心、自动配置、日志（SLF4J + Logback）等 |
| spring-boot-starter-json | 处理 JSON 序列化/反序列化（依赖 jackson-databind、jackson-core 等） |
| spring-boot-starter-tomcat | 内嵌 Tomcat 容器（tomcat-embed-core 等），无需外部部署，`java -jar` 直接启动 |
| tomcat-embed-websocket | 支持 WebSocket（Web 场景默认包含） |
| spring-web | Spring Web 基础模块（HTTP 请求、Servlet 相关核心类） |
| spring-webmvc | Spring MVC 核心模块（实现 MVC 架构、视图解析、请求映射等） |

**2. 其他常用 Starter 及核心能力**

| Starter 名称 | 核心依赖/能力 |
| --- | --- |
| spring-boot-starter-jdbc | 整合 spring-jdbc + HikariCP（默认连接池），支持 JDBC 操作数据库 |
| spring-boot-starter-data-jpa | 整合 hibernate-core、spring-data-jpa，实现 JPA 持久化 |
| spring-boot-starter-redis | 整合 lettuce-core（默认客户端）、spring-data-redis，支持 Redis 操作 |
| spring-boot-starter-security | 整合 spring-security-web、spring-security-config，实现认证/授权 |
| spring-boot-starter-mybatis | MyBatis 官方 Starter，整合 mybatis、mybatis-spring，支持 MyBatis 持久化 |
| spring-boot-starter-test | 整合 JUnit、Mockito、AssertJ 等，支持单元测试 |

### 三、使用示例

以 `spring-boot-starter-web` 为例，只需在 Maven 的 `pom.xml` 中引入以下依赖，即可快速开发 Web 接口：

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
    <!-- 无需指定版本，由 spring-boot-starter-parent 统一管理 -->
</dependency>
```

然后编写一个简单的 Controller：

```java
@RestController
public class HelloController {

    @GetMapping("/hello")
    public String hello() {
        return "Hello SpringBoot";
    }
}
```

无需配置 DispatcherServlet、视图解析器、Jackson 转换器等，Starter 已自动完成所有配置。

### 总结

1. **starter 核心本质**：是 SpringBoot 对功能依赖的"一站式整合包"，通过预定义依赖和自动配置实现"引入即能用"，核心解决依赖管理和配置繁琐的问题；
2. **典型示例**：`spring-boot-starter-web` 整合了 Spring MVC、内嵌 Tomcat、Jackson 等依赖，是 Web 开发的基础；
3. **核心优势**：约定优于配置，降低依赖冲突风险，提升开发效率，这也是 SpringBoot 相比传统 Spring 的核心优势之一。

---

<a id="05"></a>

## 05、SpringBoot 的父依赖（spring-boot-starter-parent）有什么作用？如果不使用父依赖该如何配置？

### 一、spring-boot-starter-parent 的核心作用

`spring-boot-starter-parent` 是 SpringBoot 提供的一个 Maven 父 POM，是 SpringBoot "约定优于配置"思想的又一体现，核心作用可归纳为以下 4 点：

**1. 统一管理依赖版本（最核心）**

- 父 POM 内部继承了 `spring-boot-dependencies`，为 Spring 生态常用依赖（spring-core、jackson、mybatis 等）声明了默认版本号；
- 开发者在 `pom.xml` 中引入 Starter 时**无需指定 `<version>`**，Maven 会自动匹配兼容的版本；
- 避免了手动指定版本导致的版本冲突（如 Spring 核心包与 SpringBoot 版本不兼容），降低依赖管理成本。

**2. 配置默认的 Maven 插件**

- `maven-compiler-plugin`：约定编译源码/目标版本与参数；
- `spring-boot-maven-plugin`：提供 `repackage` 能力，把项目打包成可执行 jar；
- `maven-resources-plugin`：统一资源过滤规则。

**3. 统一编码和资源过滤规则**

- 默认编码为 `UTF-8`，无需手动配置 `<project.build.sourceEncoding>`；
- 配置了默认的资源过滤规则，可识别 `application.properties` / `application.yml`，支持 SpringBoot 的配置文件加载逻辑。

**4. 定义默认的插件配置与打包约定**

- 统一了插件版本、资源目录、打包行为，保证多模块工程构建行为一致。

### 二、不使用父依赖的替代配置方案

在实际开发中（如公司有统一父 POM、需要继承其他父工程），不能使用 `spring-boot-starter-parent` 时，需要通过**导入依赖管理（BOM）+ 手动配置插件**实现等效效果，核心步骤如下：

```xml
<!-- 方式一：使用父依赖（常规写法） -->
<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>3.2.0</version>
    <relativePath/>
</parent>
```

```xml
<!-- 方式二：不使用父依赖，改用 dependencyManagement 导入 BOM -->
<dependencyManagement>
    <dependencies>
        <!-- 引入 SpringBoot 的依赖管理 BOM（物料清单） -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-dependencies</artifactId>
            <version>3.2.0</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>

<dependencies>
    <!-- 引入 starter 时仍无需指定版本（由上面的 dependencyManagement 管理） -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
</dependencies>

<build>
    <plugins>
        <!-- spring-boot 打包插件必须手动配置，否则无法打包为可执行 JAR -->
        <plugin>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-maven-plugin</artifactId>
            <version>3.2.0</version>
            <executions>
                <execution>
                    <goals>
                        <goal>repackage</goal>
                    </goals>
                </execution>
            </executions>
        </plugin>
    </plugins>
</build>
```

**关键配置解释**

- `dependencyManagement` + `import`：这是替代父依赖版本管理的核心，`spring-boot-dependencies` 是 SpringBoot 的依赖版本 BOM，以 import 方式导入后，所有 starter 依赖仍无需手动指定版本；
- `spring-boot-maven-plugin` 必须显式声明，否则会丢失编译版本控制和可执行 JAR 打包能力；
- **版本一致性**：`spring-boot-dependencies` 和 `spring-boot-maven-plugin` 的版本必须保持一致，否则可能出现兼容性问题；
- 不使用父依赖时，编译版本、编码、资源过滤等默认约定都需要手动补充配置。

### 总结

1. `spring-boot-starter-parent` 的核心价值是**统一依赖版本 + 统一插件与构建约定**，是 SpringBoot 简化构建配置的核心；
2. 不使用父依赖的核心替代方案：通过 `dependencyManagement` 导入 `spring-boot-dependencies`（BOM）接管版本管理，并手动配置 `spring-boot-maven-plugin` 和编译插件；
3. 关键注意点：替代配置时需保证 SpringBoot 依赖版本和插件版本一致，且手动补充编译版本、编码等默认配置。

---

<a id="06"></a>

## 06、如何在 SpringBoot 中读取自定义配置文件？

### 一、核心实现方法

SpringBoot 读取自定义配置文件主要有以下几种主流方式，覆盖不同使用场景：

**1. 使用 @PropertySource 注解（基础方式）**

适用于读取**非 application 系列**的自定义 `.properties` 文件（注意：`@PropertySource` 原生不支持 `.yml`，需自定义解析器）。

步骤 1：创建自定义配置文件 `src/main/resources/myconfig.properties`

```properties
# 自定义配置内容
app.name=MySpringBootApp
app.version=1.0.0
```

步骤 2：配置类中加载并绑定配置

```java
@Configuration
@PropertySource(value = "classpath:myconfig.properties", encoding = "UTF-8") // 加载自定义配置文件
public class CustomConfig {

    @Value("${app.name}")   // 绑定单个配置项
    private String appName;

    public String getAppName() {   // 提供 getter 方法供外部调用
        return appName;
    }
}
```

使用：

```java
@RestController
public class ConfigController {

    @Autowired
    private CustomConfig customConfig;

    @GetMapping("/config")
    public String getConfig() {
        return customConfig.getAppName();
    }
}
```

**2. 使用 @ConfigurationProperties 注解（推荐，批量绑定）**

示例：读取自定义 `myconfig.yml` 文件

步骤 1：创建自定义 YAML 配置文件 `src/main/resources/myconfig.yml`

```yaml
app:
  config:
    name: MySpringBootApp
    version: 1.0.0
    author: weilengdeyu
```

步骤 2：配置类加载文件 + 实体类批量绑定

```java
// 1. 加载自定义 YAML 文件（配合自定义 YAML 解析器）
@Configuration
@PropertySource(value = "classpath:myconfig.yml", factory = YamlPropertySourceFactory.class)
public class YamlConfigLoader {
}

// 2. 启用配置属性绑定 + 3. 批量绑定配置项
@Component
@ConfigurationProperties(prefix = "app.config") // 指定配置前缀
public class AppConfigProperties {

    private String name;
    private String version;
    private String author;

    // 必须生成 getter/setter，否则无法绑定
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }

    public String getVersion() { return version; }
    public void setVersion(String version) { this.version = version; }

    public String getAuthor() { return author; }
    public void setAuthor(String author) { this.author = author; }
}
```

**3. 使用 Environment 接口（灵活读取）**

```java
@RestController
public class EnvController {

    @Autowired
    private Environment env;

    @GetMapping("/env")
    public String getEnv() {
        // 读取自定义配置文件中的项
        String name = env.getProperty("app.name");
        // 支持默认值（配置项不存在时使用）
        String version = env.getProperty("app.version", "1.0.0");
        return name + "-" + version;
    }
}
```

**4. 手动加载配置文件（底层方式）**

适用于脱离 Spring 容器、或需要自定义加载逻辑的场景，直接使用 Properties 或 YAML 解析库读取。

```java
public class ManualConfigLoader {

    public static void main(String[] args) throws Exception {
        Properties props = new Properties();
        try (InputStream fis = new ClassPathResource("myconfig.properties").getInputStream()) {
            props.load(fis);   // 加载类路径下的自定义配置文件
        }
        // 获取配置项
        String appName = props.getProperty("app.name");
        System.out.println("手动加载配置：" + appName);
    }
}
```

### 二、关键注意事项

1. **编码问题**：读取含中文的 `.properties` 时需指定 `encoding = "UTF-8"`，否则会出现乱码；
2. **YAML 支持**：`@PropertySource` 原生不支持 `.yml`，需自定义 `YamlPropertySourceFactory`；
3. **配置优先级**：自定义配置文件的优先级低于 `application.yml/properties`，若存在同名配置，后者会覆盖前者；
4. **动态刷新**：上述基础方式不支持配置动态刷新，若需实时生效，需结合 `@RefreshScope`（Spring Cloud 场景）；
5. **路径问题**：配置文件路径推荐使用 `classpath:` 前缀（类路径），避免绝对路径导致部署环境问题。

### 总结

SpringBoot 读取自定义配置文件的核心方法可归纳为 3 类：

1. **基础绑定**：使用 `@PropertySource` + `@Value`，适合少量配置项，简单易上手；
2. **批量绑定**：使用 `@ConfigurationProperties`，适合多配置项，支持类型转换和校验，是企业开发推荐方案；
3. **关键要点**：`@PropertySource` 需处理 YAML 解析和编码问题，`@ConfigurationProperties` 需定义前缀并生成 getter/setter，配置路径优先使用类路径避免环境问题。

---

<a id="07"></a>

## 07、@ConfigurationProperties 和 @Value 注解的区别是什么？分别适用于什么场景？

### 一、核心区别对比

| 特性 | @ConfigurationProperties | @Value |
| --- | --- | --- |
| 绑定方式 | 批量绑定配置文件中的属性，支持前缀 | 单个绑定，需手动指定配置项键名 |
| 松散绑定支持 | 支持（`user-name`、`user_name`、`USER_NAME` 均可绑定到 `userName`） | 不支持（必须严格匹配键名，如 `${user.user-name}`） |
| 复杂类型支持 | 原生支持 List、Map、嵌套对象（自动类型转换） | 仅支持简单类型，List/Map 需手动处理 |
| SpEL 表达式支持 | 不支持 | 支持（如 `${T(java.lang.Math).random() * 100}`） |
| 校验功能 | 支持（配合 `@Validated` + JSR-303 注解，如 `@NotBlank`、`@Min`） | 不支持 |
| 前缀支持 | 支持（通过 `prefix` 属性指定，如 `prefix = "user"`） | 不支持，需逐个指定完整键名 |
| 应用场景 | 批量绑定一组相关配置（如数据源、第三方服务配置） | 单个/零散配置项的绑定（如单个开关、常量值） |

### 二、详细解释与代码示例

**1. @ConfigurationProperties**

核心作用：**批量绑定**配置文件中"一组具有相同前缀"的属性到一个 Java 类中，适合管理"一组相关的配置"。

配置文件（application.yml）：

```yaml
user:
  name: weilengdeyu
  age: 25
  hobbies: 篮球,游泳,读书   # 列表类型
  address:                # 嵌套对象
    province: 北京
    city: 朝阳区
```

配置绑定类：

```java
@Component  // 注册为 Bean，也可通过 @EnableConfigurationProperties 启用
@ConfigurationProperties(prefix = "user")   // 批量绑定前缀为 user 的所有配置
@Validated                                   // 开启校验
public class UserProperties {

    private String name;

    @Min(18)                                 // 校验年龄最小值
    private Integer age;

    private List<String> hobbies;

    private Address address;                 // 嵌套自定义对象

    // 省略 getter/setter、静态内部类 Address
    public static class Address {
        private String province;
        private String city;
        // 省略 getter/setter
    }
}
```

关键特性：

- **松散绑定**：配置文件中 `user-name`、`user_name`、`USER_NAME` 都能绑定到 `userName`；
- **自动类型转换**：无需手动处理 List、Map 等复杂类型；
- **支持校验**：配合 JSR-303 注解（`@Min`、`@NotBlank`）校验配置值合法性。

**2. @Value**

核心作用：**单个绑定**配置文件中的属性，支持 SpEL 表达式，适合"零散、单个"的配置项。

```java
@Component
public class ValueDemo {

    // 绑定单个配置项
    @Value("${user.name}")
    private String userName;

    // 支持 SpEL 表达式（随机数）
    @Value("${T(java.lang.Math).random() * 100}")
    private double randomNum;

    // 设置默认值（配置不存在时使用）
    @Value("${user.age:18}")
    private Integer age;
}
```

关键特性：

- **无松散绑定**：必须严格匹配配置键名（`${user-name}` 不能绑定到 `userName`）；
- **列表需手动分割**：如 `@Value("${user.hobbies}")` 得到的是字符串，需手动 split 成 List；
- **支持 SpEL**：可直接执行表达式（如计算、调用静态方法），这是 `@ConfigurationProperties` 不具备的。

### 三、各自适用场景

**1. @ConfigurationProperties 适用场景**

- **配置项数量多**：批量绑定可减少重复代码，提高可维护性；
- **需要复杂类型**：List、Map、嵌套对象等结构化配置；
- **需要配置校验**：确保配置值符合业务规则（如端口号不能小于 0、密码不能为空）。

**2. @Value 适用场景**

- **临时、简单的配置绑定**：无需批量管理，仅需单个值的场景；
- **需要 SpEL 能力**：如随机值、调用静态方法、简单运算；
- **需要默认值**：使用 `${key:默认值}` 语法很方便。

**3. 补充**：实际开发中可结合使用，比如核心配置组用 `@ConfigurationProperties` 管理，零散的开关/常量用 `@Value` 绑定。

### 总结

1. `@ConfigurationProperties` 是"**批量绑定 + 松散绑定 + 类型安全 + 校验**"，适合结构化的配置组；
2. `@Value` 是"**单个绑定 + 支持 SpEL + 仅简单类型**"，适合零散配置项；
3. 企业级项目中优先使用 `@ConfigurationProperties`，可读性和可维护性更好，`@Value` 只作为补充。

---

<a id="08"></a>

## 08、SpringBoot 启动时会扫描哪些包下的注解？如何自定义扫描包路径？

### 一、SpringBoot 启动时默认的扫描规则

SpringBoot 启动类上的 `@SpringBootApplication` 注解是核心入口，它决定了默认的扫描范围，核心逻辑如下：

**1. 核心注解拆解**

`@SpringBootApplication` 是一个复合注解，核心包含三个关键注解，其中 `@ComponentScan` 负责注解扫描：

```java
@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
@SpringBootConfiguration      // 等同于 @Configuration
@EnableAutoConfiguration      // 自动配置核心
@ComponentScan                // 注解扫描核心
public @interface SpringBootApplication {
    ...
}
```

**2. 默认扫描范围**

`@ComponentScan` 若未显式指定 `basePackages` 或 `basePackageClasses`，则默认扫描：

- **启动类所在的包**；
- **该包下的所有子包**。

示例：如果启动类 `DemoApplication` 的包路径是 `com.weilengdeyu.demo`，那么默认扫描 `com.weilengdeyu.demo` 及其所有子包下的类。

**被扫描的核心注解**：`@Component`、`@Controller`、`@RestController`、`@Service`、`@Repository`、`@Configuration`、`@ComponentScan` 等都会被扫描并注册为 Spring Bean。

### 二、自定义扫描包路径的几种方式

实际开发中，若需要扫描启动类包外的路径（如公共模块 `com.weilengdeyu.common`），可通过以下 3 种方式：

**方式 1：通过 @SpringBootApplication 的 scanBasePackages 属性（推荐）**

```java
// 启动类：自定义扫描 com.weilengdeyu.demo（默认）+ com.weilengdeyu.common 包
@SpringBootApplication(scanBasePackages = {"com.weilengdeyu.demo", "com.weilengdeyu.common"})
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```

补充：也可使用 `scanBasePackageClasses`（通过类指定包），更类型安全（避免包名拼写错误）：

```java
// 扫描 DemoApplication 所在包 + CommonConfig 所在包
@SpringBootApplication(scanBasePackageClasses = {DemoApplication.class, CommonConfig.class})
public class DemoApplication { ... }
```

**方式 2：显式添加 @ComponentScan 注解**

直接在启动类上添加 `@ComponentScan`，手动指定扫描路径（注意：若显式添加 `@ComponentScan`，会**覆盖** `@SpringBootApplication` 的默认扫描规则）。

```java
// 显式指定扫描包，覆盖默认规则
@ComponentScan(basePackages = {"com.weilengdeyu.demo", "com.weilengdeyu.common"})
@SpringBootApplication
public class DemoApplication { ... }
```

注意事项：

- 若同时使用 `@SpringBootApplication(scanBasePackages)` 和 `@ComponentScan`，以 `@ComponentScan` 为准；
- 可通过 `excludeFilters` 排除不需要扫描的包/类（如排除特定注解的类）。

**方式 3：通过 SpringApplication 编程式指定（进阶）**

若需要动态控制扫描路径，可通过 `SpringApplication` 或 `SpringApplicationBuilder` 编程式配置：

```java
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication app = new SpringApplication(DemoApplication.class);
        // 自定义扫描包（底层仍是设置 ComponentScan 的路径）
        app.setSources(...);
        app.run(args);
    }
}
```

### 三、关键补充

**1. 只扫描特定类，不扫描整个包**

若不想扫描整个包，只想注册特定类为 Bean，可通过 `@Import` 注解手动导入，无需依赖包扫描：

```java
@Import({CommonService.class, CustomConfig.class})   // 手动导入类
@SpringBootApplication
public class DemoApplication { ... }
```

**2. 自动配置类的扫描规则**

SpringBoot 的自动配置类（如 `DataSourceAutoConfiguration`）**不在包扫描范围内**，而是通过 `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` 文件加载，与业务包扫描无关。

**3. 包扫描失效的常见原因**

- 启动类 `@SpringBootApplication` 的位置不正确（没放在根包），导致组件未被扫描到；
- 显式添加 `@ComponentScan` 时遗漏了核心包（覆盖了默认规则）；
- 类未加 `@Component` 及其派生注解（如普通类未加 `@Service`，不会被扫描）。

### 总结

1. **默认扫描规则**：SpringBoot 默认扫描启动类所在包及其所有子包，核心由 `@ComponentScan` 实现；
2. **自定义扫描方式**：优先使用 `@SpringBootApplication(scanBasePackages)`，也可显式加 `@ComponentScan` 或编程式配置；
3. **关键注意**：显式 `@ComponentScan` 会覆盖默认规则，若需扫描多包需完整指定，避免遗漏核心业务包。

---

<a id="09"></a>

## 09、SpringBoot 支持哪些日志框架？默认使用的是哪个？如何配置日志级别和输出格式？

### 一、SpringBoot 支持的日志框架

SpringBoot 遵循"日志抽象 + 具体实现"的设计思路，对主流日志框架提供了开箱即用的支持，核心分为两层：

**1. 日志抽象层（门面）**

- **SLF4J**（Simple Logging Facade for Java）：SpringBoot 统一使用 SLF4J 作为日志抽象层，目的是**解耦业务代码与具体日志实现**，让代码不依赖特定日志框架（切换 Logback/Log4j2 无需修改业务代码）；
- **Commons Logging**：早期 Java 日志抽象，SpringBoot 也兼容，但官方推荐使用 SLF4J。

**2. 日志实现层（底层）**

- **Logback**：默认实现，轻量级、性能好，是 SLF4J 的原生实现，与 SpringBoot 深度集成；
- **Log4j2**：Apache 出品，功能强大（支持异步日志、自定义插件），性能优于 Logback（高并发场景推荐）；
- **JUL（java.util.logging）**：JDK 自带，SpringBoot 可通过桥接支持；
- **Log4j**：早期日志框架，SpringBoot 仅兼容（不推荐，存在性能和安全问题）。

### 二、SpringBoot 默认日志框架

SpringBoot 默认使用 **SLF4J + Logback** 作为日志组合：

- **核心依赖**：`spring-boot-starter-logging`（所有 `spring-boot-starter` 都会默认引入该依赖，无需手动添加）；
- **日志级别**：默认 `INFO`（根日志级别），输出到控制台，不默认写入文件；
- **依赖处理**：SpringBoot 会自动排除项目中冲突的日志依赖（如 Commons Logging），确保统一使用 SLF4J 门面。

日志级别从低到高分为：`TRACE < DEBUG < INFO < WARN < ERROR < FATAL < OFF`，级别越高输出的日志越少（如设置为 WARN 时，仅输出 WARN/ERROR/FATAL 级别的日志）。

### 三、配置日志级别

**方式 1：通过配置文件（推荐）**

YAML 格式（application.yml）：

```yaml
logging:
  level:
    # 1. 全局日志级别（根级别）
    root: INFO
    # 2. 特定包/类的日志级别（优先级高于全局）
    com.weilengdeyu.demo.controller: DEBUG   # 控制层包日志级别为 DEBUG
    com.weilengdeyu.demo.service: WARN       # 服务层包日志级别为 WARN
    org.springframework: ERROR              # Spring 框架日志级别为 ERROR
    com.weilengdeyu.demo.util.LogTest: TRACE # 特定类的日志级别
```

Properties 格式（application.properties）：

```properties
# 全局日志级别
logging.level.root=INFO
# 特定包/类的日志级别
logging.level.com.weilengdeyu.demo.controller=DEBUG
logging.level.org.springframework=ERROR
```

**方式 2：命令行参数配置（运行时覆盖）**

启动 jar 包时通过 `--` 参数覆盖配置文件的日志级别，适合临时调试：

```bash
java -jar demo.jar --logging.level.com.weilengdeyu.demo.controller=DEBUG
```

**方式 3：代码中动态配置（进阶）**

适合需要根据业务逻辑动态调整日志级别的场景（以 Logback 为例）：

```java
import ch.qos.logback.classic.Level;
import ch.qos.logback.classic.LoggerContext;
import org.slf4j.LoggerFactory;

// 获取指定包的 Logger
LoggerContext context = (LoggerContext) LoggerFactory.getILoggerFactory();
ch.qos.logback.classic.Logger logger = context.getLogger("com.weilengdeyu.demo.controller");
// 动态设置级别为 DEBUG
logger.setLevel(Level.DEBUG);
```

### 四、配置日志输出格式

**1. 控制台输出格式配置（简单自定义）**

```yaml
logging:
  pattern:
    # 控制台输出格式（自定义）
    console: "%d{yyyy-MM-dd HH:mm:ss.SSS} [%thread] %-5level %logger{50} - %msg%n"
    # 日志文件输出格式（若开启文件输出）
    file: "%d{yyyy-MM-dd HH:mm:ss.SSS} [%thread] %-5level %logger{50} - %msg%n"
```

格式说明：

- `%d{...}`：时间戳（可自定义格式）；
- `%thread`：线程名；
- `%-5level`：日志级别（占 5 个字符，左对齐）；
- `%logger{50}`：日志器名称（类/包名，最多显示 50 个字符）；
- `%msg`：日志消息；
- `%n`：换行符。

**2. 复杂格式（Logback 配置文件）**

若需要更复杂的格式（如不同级别日志显示不同颜色、输出到不同文件），可自定义 Logback 配置文件（SpringBoot 会自动加载以下命名的配置文件）：

- `logback-spring.xml`（推荐，支持 Spring 占位符）；
- `logback.xml`（原生 Logback 配置，不支持 Spring 特性）。

```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
    <!-- 控制台输出 appender -->
    <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
        <encoder>
            <!-- 自定义格式，支持 ANSI 颜色（SpringBoot 已集成） -->
            <pattern>%d{HH:mm:ss.SSS} %highlight(%-5level) [%thread] %cyan(%logger{50}) - %msg%n</pattern>
        </encoder>
    </appender>

    <!-- 根日志配置 -->
    <root level="INFO">
        <appender-ref ref="CONSOLE"/>
    </root>

    <!-- 特定包日志级别 -->
    <logger name="com.weilengdeyu.demo.controller" level="DEBUG"/>
</configuration>
```

**3. 日志文件输出配置**

默认日志仅输出到控制台，配置文件输出需指定文件路径和滚动策略：

```yaml
logging:
  file:
    name: ./logs/demo.log     # 输出到项目根目录下的 logs/demo.log
  logback:
    rollingpolicy:
      max-file-size: 10MB     # 单个文件最大 10MB
      max-history: 7          # 保留 7 天的日志文件
      clean-history-on-start: true   # 启动时清理过期日志
```

### 五、切换日志框架（如 Logback → Log4j2）

1. 排除 `spring-boot-starter-logging` 依赖；
2. 引入 `spring-boot-starter-log4j2` 依赖。

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
    <!-- 排除默认的 Logback 依赖 -->
    <exclusions>
        <exclusion>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-logging</artifactId>
        </exclusion>
    </exclusions>
</dependency>

<!-- 引入 Log4j2 依赖 -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-log4j2</artifactId>
</dependency>
```

### 总结

1. **日志框架支持**：SpringBoot 以 SLF4J 作为日志门面，默认实现是 Logback，也支持 Log4j2、JUL 等；
2. **日志级别配置**：优先通过 application.yml/properties 配置（全局 root + 特定包/类），也可用命令行或代码动态调整；
3. **输出格式配置**：简单场景用配置文件的 `logging.pattern`，复杂场景自定义 `logback-spring.xml`，同时支持日志文件输出和滚动策略。

---

<a id="10"></a>

## 10、SpringBoot 自动配置的实现流程（从启动到自动配置生效的关键步骤）？

### 一、自动配置核心概念

先明确两个核心前提，理解后能更清晰梳理流程：

- **自动配置目标**：SpringBoot 自动识别场景（如引入 `spring-boot-starter-web` 依赖），自动注册相关 Bean，无需开发者手写配置；
- **核心注解/类**：`@SpringBootApplication`（入口）、`@EnableAutoConfiguration`（自动配置开关）、`AutoConfigurationImportSelector`（自动配置类加载器）、`META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`（自动配置类清单）。

### 二、自动配置完整实现流程（8 个关键步骤）

**步骤 1：启动类执行 SpringApplication.run()，触发上下文初始化**

执行启动类 main 方法中的 `SpringApplication.run(DemoApplication.class, args)` 时，SpringBoot 会初始化 `SpringApplication` 实例，并启动 Spring 应用上下文（`ApplicationContext`），这是所有自动配置的入口。

**步骤 2：解析 @SpringBootApplication 注解，激活自动配置开关**

`@SpringBootApplication` 是复合注解，核心是 `@EnableAutoConfiguration`，该注解是自动配置的"总开关"：

```java
@SpringBootConfiguration
@EnableAutoConfiguration    // 核心：开启自动配置
@ComponentScan
public @interface SpringBootApplication { ... }
```

`@EnableAutoConfiguration` 的核心作用是触发自动配置类的加载。

**步骤 3：@EnableAutoConfiguration 引入 AutoConfigurationImportSelector**

`@EnableAutoConfiguration` 内部通过 `@Import(AutoConfigurationImportSelector.class)` 导入关键类 `AutoConfigurationImportSelector`，这个类是自动配置的"核心加载器"：

```java
@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
@Import(AutoConfigurationImportSelector.class)   // 核心导入
public @interface EnableAutoConfiguration { ... }
```

**步骤 4：AutoConfigurationImportSelector 加载自动配置类清单**

`AutoConfigurationImportSelector` 的核心方法是 `selectImports()`，该方法完成两件关键事：

1. **加载自动配置类全限定名**：
   - SpringBoot 2.7+ 版本：从 `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` 文件中读取所有自动配置类的全限定名（如 `org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration`）；
   - 2.7 之前版本：从 `META-INF/spring.factories` 文件的 `org.springframework.boot.autoconfigure.EnableAutoConfiguration` 键下读取；
2. **去重与过滤**：
   - 去重：排除重复的自动配置类；
   - 过滤：根据 `@Conditional` 系列注解的前置条件（是否引入相关依赖、是否配置特定属性），过滤掉不符合条件的配置类（核心是"按需加载"）。

**步骤 5：@Conditional 系列注解实现"条件化配置"**

这是自动配置"按需生效"的核心，SpringBoot 会对加载的自动配置类，通过 `@Conditional` 注解判断是否满足生效条件：

| 注解 | 作用（生效条件） |
| --- | --- |
| @ConditionalOnClass | 类路径下存在指定类（如引入 web 依赖则加载 WebMvcAutoConfiguration） |
| @ConditionalOnMissingClass | 类路径下不存在指定类 |
| @ConditionalOnBean | Spring 容器中存在指定 Bean |
| @ConditionalOnMissingBean | Spring 容器中不存在指定 Bean（用户自定义优先） |
| @ConditionalOnProperty | 配置文件中存在指定属性（如 server.port） |
| @ConditionalOnWebApplication | 当前应用是 Web 应用 |

**步骤 6：自动配置类注册核心 Bean 到 Spring 容器**

满足条件的自动配置类会被 Spring 解析，类中通过 `@Bean` 注解注册相关核心 Bean 到容器：

```java
@Bean
@ConditionalOnMissingBean(DispatcherServlet.class)   // 用户未自定义则自动注册
public DispatcherServlet dispatcherServlet() { ... }
```

核心逻辑：用户自定义 Bean 优先于自动配置 Bean（通过 `@ConditionalOnMissingBean` 实现），保证可覆盖性。

**步骤 7：绑定配置属性，覆盖默认值**

自动配置类会通过 `@ConfigurationProperties` 绑定配置文件（application.yml/properties）中的属性，覆盖默认值，实现"配置即定制"：

- 逻辑：自动配置类 → 引用属性类（`@ConfigurationProperties`）→ 读取配置文件 → 覆盖 Bean 的默认属性（如 `server.port=8081` 覆盖默认 8080）。

**步骤 8：自动配置类生效，Spring 容器初始化完成**

所有满足条件的自动配置类完成 Bean 注册和属性绑定后，Spring 应用上下文初始化完成，自动配置生效。

### 三、关键补充（面试加分点）

1. **用户自定义优先**：自动配置类通过 `@ConditionalOnMissingBean` 保证用户自定义的 Bean 覆盖自动配置的 Bean（如自定义 DispatcherServlet 则不会加载自动配置的实例）；
2. **排除自动配置类**：可通过 `@SpringBootApplication(exclude = {DataSourceAutoConfiguration.class})` 排除不需要的自动配置类；
3. **调试自动配置**：启动时添加参数 `--debug`，控制台会输出自动配置类的生效/未生效原因（Positive matches / Negative matches）。

### 总结

1. **核心入口**：`@SpringBootApplication` → `@EnableAutoConfiguration` 开启自动配置，导入 `AutoConfigurationImportSelector`；
2. **加载与过滤**：读取自动配置类清单，通过 `@Conditional` 注解实现"按需加载"；
3. **生效逻辑**：满足条件的配置类注册 Bean，通过 `@ConfigurationProperties` 绑定配置属性，用户自定义 Bean 优先，最终完成自动配置。

这个流程的核心是"约定大于配置"：SpringBoot 预设默认规则，通过条件判断按需加载，同时保留用户自定义的扩展点。

---

<a id="11"></a>

## 11、SpringFactoriesLoader 的作用是什么？它在自动配置中扮演了什么角色？

### 一、SpringFactoriesLoader 核心作用

`SpringFactoriesLoader` 是 Spring 框架提供的一个**工厂加载机制工具类**，核心作用是基于约定的配置文件，加载并实例化指定接口的实现类：

**1. 约定的配置文件位置**

它会扫描类路径下所有 `META-INF/spring.factories` 文件（键值对格式的属性文件，key = 接口全类名，value = 实现类全类名，多个实现类用逗号分隔）。

**2. 加载规则**

以「接口全类名」为 key、「实现类全类名」为 value，加载并实例化对应的实现类。

**3. 核心方法**

- `loadFactories(Class<T> factoryType, ClassLoader classLoader)`：加载指定接口的所有实现类（实例化）；
- `loadFactoryNames(Class<T> factoryType, ClassLoader classLoader)`：仅加载指定接口的所有实现类全类名（不实例化）。

示例：假设自定义一个接口 `MyService`，并在 `META-INF/spring.factories` 中配置：

```properties
# META-INF/spring.factories
com.example.MyService=com.example.impl.MyServiceImpl1,com.example.impl.MyServiceImpl2
```

通过 SpringFactoriesLoader 加载：

```java
List<MyService> services = SpringFactoriesLoader.loadFactories(MyService.class, classLoader);
```

### 二、SpringFactoriesLoader 在自动配置中的核心角色

SpringBoot 的「自动配置」是其核心特性，而 SpringFactoriesLoader 是实现自动配置的核心桥梁，具体作用分为以下几步：

**1. 加载自动配置类（核心环节）**

SpringBoot 启动时，会通过 SpringFactoriesLoader 扫描所有依赖包中 `META-INF/spring.factories` 文件里的 `org.springframework.boot.autoconfigure.EnableAutoConfiguration` 键，加载所有配置的自动配置类。

示例（spring-boot-autoconfigure 包中的 spring.factories 片段）：

```properties
org.springframework.boot.autoconfigure.EnableAutoConfiguration=\
org.springframework.boot.autoconfigure.cache.CacheAutoConfiguration,\
org.springframework.boot.autoconfigure.jdbc.DataSourceAutoConfiguration,\
org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration
```

**2. 触发自动配置的条件校验**

加载的自动配置类会通过 `@Conditional` 系列注解（如 `@ConditionalOnClass`、`@ConditionalOnMissingBean`）做条件校验，只有满足条件的配置类才会生效，最终完成 Bean 的自动注册。

**3. 扩展 SpringBoot 生态**

第三方框架（如 Nacos）可以通过在自己的 `META-INF/spring.factories` 中配置自动配置类，借助 SpringFactoriesLoader 被 SpringBoot 自动加载，实现"开箱即用"，这是 SpringBoot 生态扩展的核心方式。

### 总结

1. SpringFactoriesLoader 是 Spring 基于 **SPI 思想**的工厂加载工具，核心是扫描 `META-INF/spring.factories` 加载接口实现类；
2. 在自动配置中，它是**自动配置类的加载入口**，负责加载所有候选的自动配置类，是 SpringBoot 实现"自动配置"的核心底层机制；
3. 它同时支撑了 SpringBoot 生态的扩展能力，让第三方组件能无缝集成并实现自动配置。

---

<a id="12"></a>

## 12、SpringBoot 中 Bean 的加载顺序如何控制？有哪些方式？

### 一、Bean 加载顺序的核心背景

Spring 容器默认加载 Bean 的顺序不固定（通常按类名、扫描顺序等），当 Bean 之间存在依赖（如 A Bean 依赖 B Bean 初始化完成）时，若不手动控制顺序，可能出现 `NullPointerException` 或初始化异常。SpringBoot 提供了多种方式来精准控制 Bean 的加载优先级。

### 二、控制 Bean 加载顺序的具体方式

**1. 依赖关系驱动（最基础、推荐优先使用）**

Spring 容器本身会优先初始化被依赖的 Bean，这是最天然的加载顺序控制方式，无需额外配置，也是 Spring 推荐的方式。

- 实现方式：通过 `@Autowired`、构造器注入、`@Resource` 等方式声明依赖，容器会自动解析依赖链，先初始化依赖方。

```java
// 被依赖的 Bean，会先初始化
@Component
public class BeanA {
    public BeanA() { System.out.println("BeanA 初始化"); }
}

// 依赖 BeanA 的 Bean，后初始化
@Component
public class BeanB {
    @Autowired
    public BeanB(BeanA beanA) {
        System.out.println("BeanB 初始化");
    }
}
// 输出顺序：BeanA 初始化 → BeanB 初始化
```

**2. 使用 @DependsOn 注解（显式声明依赖）**

当 Bean 之间没有直接注入依赖，但逻辑上需要先初始化某个 Bean 时（如工具类 Bean、数据源 Bean），可通过 `@DependsOn` 显式声明依赖的 Bean 名称，容器会先初始化标注的 Bean。

- 适用场景：无直接注入依赖，但有初始化顺序要求（如 BeanC 需要 BeanD 先初始化完成加载配置）。

```java
@DependsOn("beanD")   // 声明依赖 BeanD，BeanD 会先初始化
@Component
public class BeanC {
    public BeanC() { System.out.println("BeanC 初始化"); }
}
// 输出顺序：BeanD 初始化 → BeanC 初始化
```

注意：`@DependsOn` 可用于类或方法（`@Bean` 注解的方法上），值为 Bean 名称（多个用数组）。

**3. 实现 Ordered 接口或使用 @Order 注解（控制加载优先级）**

这两种方式用于控制 Bean 的加载/执行优先级，数值越小，优先级越高（默认 `Ordered.LOWEST_PRECEDENCE = Integer.MAX_VALUE`）。

- 适用场景：`CommandLineRunner`、`ApplicationRunner`、`ApplicationListener` 等扩展点的执行顺序控制；
- `Ordered` 接口：实现 `getOrder()` 方法，效果与 `@Order` 一致，但更灵活（可动态返回优先级）。

```java
@Order(1)   // 优先级更高，先执行
@Component
public class MyCommandLineRunner1 implements CommandLineRunner {
    @Override
    public void run(String... args) {
        System.out.println("Runner1 执行");
    }
}

@Order(2)   // 优先级低，后执行
@Component
public class MyCommandLineRunner2 implements CommandLineRunner {
    @Override
    public void run(String... args) {
        System.out.println("Runner2 执行");
    }
}
// 输出顺序：Runner1 执行 → Runner2 执行
```

注意：**普通 @Component Bean 不能通过 @Order / Ordered 控制加载顺序**，需结合 `@DependsOn`。

**4. 控制配置类加载顺序（@Configuration 类）**

当多个 `@Configuration` 配置类中定义 Bean 时，可通过以下方式控制配置类的加载顺序，间接控制 Bean 加载顺序：

- 方式 1：`@Order` 注解：标注在 `@Configuration` 类上，控制配置类的解析顺序；
- 方式 2：`@Import` 注解：通过 `@Import(XXXConfig.class)` 显式导入配置类，被导入的配置类会先解析（可使用 `@Import` + `DeferredImportSelector` 控制优先级）。

```java
// 先加载的配置类
@Configuration
public class ConfigA {
    @Bean
    public BeanE beanE() { return new BeanE(); }
}

// 后加载的配置类
@Configuration
@Import(ConfigA.class)   // 显式导入，确保 ConfigA 先加载
public class ConfigB {
    @Bean
    public BeanF beanF() { return new BeanF(); }
}
// 输出顺序：BeanE 初始化 → BeanF 初始化
```

### 三、易错点与优先级建议

1. **@Order 对普通 @Component Bean 无效**，仅对扩展点（如 CommandLineRunner、配置类）生效，面试中需重点区分；
2. `@DependsOn` 是显式控制普通 Bean 加载顺序的核心方式，需注意 Bean 名称的正确性（与 `@Component` 默认名称或 `@Bean` 方法名一致）；
3. **优先级推荐**：依赖关系驱动 → `@DependsOn` → `@Order` / `Ordered`。

### 总结

1. 控制 SpringBoot 中 Bean 加载顺序的核心方式包括：**依赖关系驱动（天然）、@DependsOn（显式声明依赖）、@Order / Ordered（优先级控制，仅对扩展点生效）、配置类顺序控制（@Order / @Import）**；
2. 优先使用「依赖关系驱动」，这是 Spring 最原生、最稳定的方式，减少手动配置成本；
3. 核心易错点：`@Order` 不能控制普通 `@Component` Bean 的加载顺序，仅适用于特定扩展点和配置类。

---

<a id="13"></a>

## 13、SpringBoot 的内置容器有哪些？默认使用哪个？如何切换内置容器（如 Tomcat 换 Jetty）？

Java 面试中考察 SpringBoot Web 核心配置的高频问题，尤其在性能优化场景下常被问到。

### 一、SpringBoot 内置容器概述

SpringBoot 为 Web 应用提供了开箱即用的内置 Servlet 容器，无需手动配置和部署外部容器（如独立 Tomcat），极大简化了 Web 应用的开发和部署流程。这些内置容器均实现了 Servlet 规范，适配 SpringBoot 的自动配置机制。

**1. 内置容器种类**

SpringBoot 支持的核心内置容器有 3 种：

| 容器 | 特点 |
| --- | --- |
| Tomcat | 默认容器，Apache 出品，成熟稳定，生态丰富，功能全面，适用于绝大多数场景 |
| Jetty | Eclipse 出品，轻量级，异步性能好，适合长连接场景（如 WebSocket） |
| Undertow | RedHat 出品，基于 NIO 的高性能非阻塞容器，并发性能优异，内存占用低 |

**2. 默认容器**

SpringBoot 中 `spring-boot-starter-web` 依赖默认集成了 **Tomcat** 作为内置容器，这是因为 Tomcat 是业界使用最广泛的 Servlet 容器，兼容性和稳定性最优。

### 二、切换内置容器的核心原理

SpringBoot 通过「自动配置 + 依赖排除」实现容器切换：

1. **自动配置**：SpringBoot 会根据类路径下的容器依赖，自动激活对应的容器自动配置类（如 `TomcatServletWebServerFactoryAutoConfiguration`、`JettyServletWebServerFactoryAutoConfiguration`）；
2. **依赖排除**：切换容器时，需先排除默认 Tomcat 的依赖，再引入目标容器的依赖，避免类冲突。

**1. 从 Tomcat 切换到 Jetty**

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
    <!-- 排除 Tomcat 依赖 -->
    <exclusions>
        <exclusion>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-tomcat</artifactId>
        </exclusion>
    </exclusions>
</dependency>

<!-- 引入 Jetty 依赖 -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-jetty</artifactId>
</dependency>
```

**2. 从 Tomcat 切换到 Undertow**

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
    <!-- 排除 Tomcat 依赖 -->
    <exclusions>
        <exclusion>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-tomcat</artifactId>
        </exclusion>
    </exclusions>
</dependency>

<!-- 引入 Undertow 依赖 -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-undertow</artifactId>
</dependency>
```

**3. 验证切换是否成功**

启动 SpringBoot 应用，查看控制台日志，若出现 `Undertow started on port(s) 8080` 或 `Jetty started on port(s) 8080` 等关键词，说明切换成功。

### 三、进阶：自定义内置容器配置

```java
import io.undertow.Undertow;
import org.springframework.boot.web.embedded.undertow.UndertowServletWebServerFactory;
import org.springframework.boot.web.server.WebServerFactoryCustomizer;
import org.springframework.context.annotation.Configuration;

@Configuration
public class UndertowConfig implements WebServerFactoryCustomizer<UndertowServletWebServerFactory> {

    @Override
    public void customize(UndertowServletWebServerFactory factory) {
        // 设置端口
        factory.setPort(8081);
        // 自定义 Undertow 其他参数（IO 线程数、工作线程数）
        factory.addBuilderCustomizers(builder -> {
            builder.setIoThreads(4);        // IO 线程数，建议为 CPU 核心数
            builder.setWorkerThreads(16);   // 工作线程数
        });
    }
}
```

也可以通过配置文件直接调整：

```yaml
server:
  port: 8081
  undertow:
    io-threads: 4
    worker-threads: 16
```

### 总结

1. SpringBoot 内置容器有 **Tomcat（默认）、Jetty、Undertow** 三种，分别适配通用场景、长连接场景和高并发低内存场景；
2. 切换内置容器的核心步骤：**排除默认 Tomcat 依赖 → 引入目标容器（Jetty/Undertow）的 starter 依赖**；
3. 切换后可通过日志验证是否生效，也可通过配置类或配置文件自定义容器的端口、线程池等参数，满足个性化需求。

---

<a id="14"></a>

## 14、SpringBoot 中如何自定义 Starter？编写自定义 Starter 的步骤是什么？

### 一、自定义 Starter 的核心背景

SpringBoot 的 Starter（场景启动器）本质是**封装了特定功能的依赖包 + 自动配置逻辑**，目的是让开发者通过引入一个依赖就能快速使用对应功能（如 spring-boot-starter-web、mybatis-spring-boot-starter）。

**核心约定（SpringBoot 规范）**

- **命名规范**：官方 Starter 为 `spring-boot-starter-xxx`（如 spring-boot-starter-jdbc）；自定义 Starter 为 `xxx-spring-boot-starter`（如 mybatis-spring-boot-starter），用于区分；
- **核心组成**：自动配置类（实现功能自动配置）+ `META-INF/spring.factories`（指定自动配置类）+ 可选的配置属性类（接收外部配置）。

### 二、自定义 Starter 的具体步骤

以「自定义一个简单的日志工具 Starter」为例，完整步骤如下：

**步骤 1：创建 Maven 工程，规划模块结构**

通常自定义 Starter 分为两个模块（也可合并为一个）：

- `xxx-spring-boot-starter`：纯依赖包（仅管理依赖，无代码），供使用者引入；
- `xxx-spring-boot-starter-autoconfigure`：核心自动配置模块（包含配置属性类、功能类、自动配置类），由 starter 模块依赖。

优势：拆分后可灵活控制自动配置，符合 SpringBoot 官方设计思路。

**步骤 2：引入核心依赖（autoconfigure 模块）**

```xml
<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>2.7.18</version>
</parent>

<dependencies>
    <!-- SpringBoot 自动配置核心依赖 -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-autoconfigure</artifactId>
    </dependency>
    <!-- 配置属性绑定核心依赖（可选，用于接收 application.yml 配置） -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-configuration-processor</artifactId>
        <optional>true</optional>
    </dependency>
    <!-- Spring 上下文依赖 -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter</artifactId>
    </dependency>
</dependencies>
```

**步骤 3：编写配置属性类（接收外部配置）**

```java
@ConfigurationProperties(prefix = "weilengdeyu.log")   // 绑定前缀为 weilengdeyu.log 的配置
public class LogProperties {

    private String prefix = "MY-CUSTOM-LOG";

    public String getPrefix() { return prefix; }
    public void setPrefix(String prefix) { this.prefix = prefix; }
}
```

**步骤 4：编写核心功能类**

```java
public class LogService {

    private final LogProperties properties;

    // 构造器注入配置
    public LogService(LogProperties properties) {
        this.properties = properties;
    }

    // 核心方法：输出自定义格式日志
    public void log(String message) {
        System.out.println("[" + properties.getPrefix() + "] " + message);
    }
}
```

**步骤 5：编写自动配置类**

核心是通过 `@Conditional` 系列注解控制生效条件：

```java
@Configuration   // 标识为配置类
@EnableConfigurationProperties(LogProperties.class)   // 启用配置属性绑定
public class LogAutoConfiguration {

    // 注册 LogService Bean
    @Bean
    @ConditionalOnMissingBean   // 容器中没有 LogService Bean 时才注册（允许用户自定义覆盖）
    @ConditionalOnProperty(prefix = "weilengdeyu.log", name = "enabled", havingValue = "true", matchIfMissing = true)
    public LogService logService(LogProperties properties) {
        return new LogService(properties);
    }
}
```

**步骤 6：配置 spring.factories（关键）**

在 autoconfigure 模块的 `resources/META-INF` 目录下创建 `spring.factories` 文件，指定自动配置类（SpringFactoriesLoader 会扫描该文件）：

```properties
# 配置自动配置类全路径
org.springframework.boot.autoconfigure.EnableAutoConfiguration=\
com.weilengdeyu.log.autoconfigure.LogAutoConfiguration
```

> SpringBoot 2.7+ 也支持新方式：在 `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` 中直接写自动配置类全限定名，一行一个。

**步骤 7：创建 starter 依赖模块**

创建 `log-spring-boot-starter` 模块，仅依赖 autoconfigure 模块，供使用者引入：

```xml
<dependencies>
    <!-- 依赖自动配置模块 -->
    <dependency>
        <groupId>com.weilengdeyu</groupId>
        <artifactId>log-spring-boot-starter-autoconfigure</artifactId>
        <version>1.0.0</version>
    </dependency>
</dependencies>
```

**步骤 8：打包并测试自定义 Starter**

1. 执行 `mvn clean install` 安装到本地仓库；
2. 创建 SpringBoot 测试工程，引入自定义 Starter 依赖；
3. 配置自定义属性（application.yml）：

```yaml
weilengdeyu:
  log:
    prefix: MY-CUSTOM-LOG
    enabled: true
```

4. 注入并调用：

```java
@Autowired
private LogService logService;

// 调用自定义日志功能
logService.log("Hello Custom Starter!");
```

5. 运行结果：控制台输出 `[MY-CUSTOM-LOG] Hello Custom Starter!`，说明自定义 Starter 生效。

### 总结

1. 自定义 Starter 的核心是**封装自动配置逻辑**，遵循 `xxx-spring-boot-starter` 命名规范，核心组成是配置属性类 + 自动配置类 + `spring.factories`（或 AutoConfiguration.imports）；
2. **关键步骤**：创建工程 → 引入自动配置依赖 → 编写配置属性类 → 编写核心功能类 → 编写自动配置类 → 配置 spring.factories → 打包测试；
3. **核心设计思路**：通过 `@Conditional` 控制生效条件，通过 `@ConditionalOnMissingBean` 允许用户自定义 Bean 覆盖，保证扩展性；通过配置属性类接收外部配置，保证灵活性。

---

<a id="15"></a>

## 15、SpringBoot 的 ApplicationContext 初始化过程和传统 Spring 有什么不同？

### 一、核心差异的底层逻辑

传统 Spring 的 ApplicationContext 初始化是开发者主导的"手动装配"，需要显式配置资源、启动容器；而 SpringBoot 基于"约定大于配置"的理念，将这一过程封装为框架主导的"自动装配"，通过自动扫描、默认配置、启动器（Starter）等机制简化了整个流程。

### 二、初始化过程的具体差异对比

**1. 入口与启动方式**

传统 Spring：

```java
// 基于 XML 配置的传统 Spring 初始化
ApplicationContext context = new ClassPathXmlApplicationContext("applicationContext.xml");

// 基于注解配置的传统 Spring 初始化
AnnotationConfigApplicationContext ctx = new AnnotationConfigApplicationContext(AppConfig.class);
ctx.refresh();   // 显式触发容器刷新（核心初始化步骤）
```

SpringBoot：

```java
@SpringBootApplication
public class BootApp {
    public static void main(String[] args) {
        // 一行代码完成 ApplicationContext 初始化 + 启动
        SpringApplication.run(BootApp.class, args);
    }
}
```

框架自动完成容器创建、刷新，无需手动调用 `refresh()`。

**2. 核心初始化流程差异**

| 阶段 | 传统 Spring | SpringBoot |
| --- | --- | --- |
| 配置加载 | 显式指定 XML/配置类，无默认配置 | 自动扫描 `@SpringBootApplication` 所在包，默认加载 application.properties/yml，通过 `@EnableAutoConfiguration` 自动装配 Starter 配置 |
| 容器创建 | 手动选择 ApplicationContext 实现类（如 ClassPathXmlApplicationContext） | 自动推断容器类型：Web 环境默认 `AnnotationConfigServletWebServerApplicationContext`，非 Web 环境默认 `AnnotationConfigApplicationContext` |
| 刷新容器 | 开发者手动调用 `refresh()`，仅执行核心容器初始化（Bean 定义加载、实例化等） | `SpringApplication.run()` 内部自动调用 `refresh()`，并扩展了流程 |
| 配置扩展 | 需手动注册 BeanPostProcessor、PropertyPlaceholderConfigurer 等 | 自动注册核心后置处理器，通过 spring.factories 加载自动配置类，无需手动扩展 |

**3. 关键机制差异**

- **自动配置（AutoConfiguration）**：传统 Spring 无此机制，所有 Bean 需开发者手动定义；SpringBoot 通过 `META-INF/spring.factories` 中配置的 AutoConfiguration 类，根据类路径下的依赖（如 tomcat-starter）自动注册 Bean，例如 `DataSourceAutoConfiguration` 自动配置数据源。
- **内嵌服务器**：传统 Spring 需外部部署到 Web 服务器（如 Tomcat），容器仅处理 Bean 管理；SpringBoot 在 ApplicationContext 初始化时，会根据 `spring-boot-starter-web` 自动启动内嵌 Tomcat，无需外部服务器，实现"可执行 JAR"。
- **环境与配置管理**：传统 Spring 需手动配置 propertySources，读取配置文件；SpringBoot 自动整合 Environment，支持多环境（profile）、配置优先级（命令行 > 配置文件 > 默认值）。

### 三、完整流程对比

**传统 Spring 初始化流程**

1. 开发者创建 ApplicationContext 实例，指定配置源（XML/配置类）；
2. 调用 `refresh()` 方法，执行容器核心初始化：
   - 加载 Bean 定义（BeanDefinitionReader）；
   - 注册 Bean 后置处理器；
   - 实例化所有单例 Bean；
3. 容器初始化完成，开发者手动获取 Bean 使用。

**SpringBoot 初始化流程**

1. 执行 `SpringApplication.run()`，初始化 SpringApplication 实例：
   - 推断应用类型（Web / 非 Web）；
   - 加载 ApplicationContextInitializer、ApplicationListener；
2. 启动 SpringApplication，创建 ConfigurableApplicationContext：
   - 根据应用类型创建对应 ApplicationContext 实现类；
3. 调用 `refresh()` 刷新容器（复用 Spring 核心逻辑），并扩展：
   - 启动内嵌 Web 服务器（Web 环境）；
   - 执行自动配置类，注册自动装配的 Bean；
4. 执行 ApplicationRunner / CommandLineRunner，完成启动后回调；
5. 返回初始化完成的 ApplicationContext。

### 总结

1. **主导方不同**：传统 Spring 是开发者手动主导容器初始化，需显式配置所有步骤；SpringBoot 是框架自动主导，封装了初始化细节，开发者只需一行 `run()` 方法；
2. **核心扩展不同**：SpringBoot 在传统 Spring 的 `refresh()` 基础上，增加了自动配置、内嵌服务器启动、环境初始化等扩展，实现"零配置启动"；
3. **配置方式不同**：传统 Spring 依赖显式配置（XML/注解），SpringBoot 基于"约定大于配置"，通过 starter 和自动配置类减少手动配置。

核心本质是：SpringBoot 并未改变 Spring 核心的 ApplicationContext 生命周期（如 `refresh()` 流程），而是对初始化过程做了封装、扩展和自动化，降低了开发者的配置成本，适配微服务/快速开发的场景。

---

<a id="16"></a>

## 16、SpringBoot 中 @SpringBootApplication 注解包含哪些子注解？各自的作用？

### 一、@SpringBootApplication 核心构成

`@SpringBootApplication` 是一个组合注解（复合注解），核心由 **3 个关键注解**组成，同时还包含一些辅助元注解（如 `@Target`、`@Retention` 等，面试中重点关注核心功能注解）。其源码简化后如下：

```java
@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
@Documented
@Inherited
@SpringBootConfiguration          // 核心子注解 1
@EnableAutoConfiguration          // 核心子注解 2
@ComponentScan(excludeFilters = { // 核心子注解 3
        @Filter(type = FilterType.CUSTOM, classes = TypeExcludeFilter.class),
        @Filter(type = FilterType.CUSTOM, classes = AutoConfigurationExcludeFilter.class)
})
public @interface SpringBootApplication {
    // 省略属性（如 exclude、scanBasePackages 等）
}
```

### 二、核心子注解及作用详解

**1. @SpringBootConfiguration**

- **本质**：是 `@Configuration` 的"别名注解"，源码中直接标注了 `@Configuration`，因此它的核心作用和 `@Configuration` 完全一致；
- **核心作用**：
  - 标识当前类是一个配置类，等价于传统 Spring 中的 XML 配置文件（如 applicationContext.xml）；
  - 配置类中可以通过 `@Bean` 注解定义自定义的 Bean，这些 Bean 会被 Spring 容器管理。

```java
@SpringBootApplication   // 包含 @SpringBootConfiguration
public class DemoApplication {

    @Bean   // 定义自定义 Bean，等价于 XML 中的 <bean> 标签
    public UserService userService() {
        return new UserService();
    }
}
```

- **面试关键点**：`@SpringBootConfiguration` 与 `@Configuration` 无本质区别，SpringBoot 封装它是为了语义化更清晰（明确这是 SpringBoot 的配置类）。

**2. @EnableAutoConfiguration（最核心）**

- **字面含义**："启用自动配置"，是 SpringBoot "约定大于配置"理念的核心实现；
- **原理**：通过 `SpringFactoriesLoader` 加载 `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`（旧版为 `spring.factories`）中配置的 AutoConfiguration 类，结合 `@Conditional` 系列注解（如 `@ConditionalOnClass`、`@ConditionalOnMissingBean`），按需把自动配置类注册为 Bean 并创建对应 Bean：
  - 当项目引入 `spring-boot-starter-web` 依赖时，`@EnableAutoConfiguration` 会自动加载 `WebMvcAutoConfiguration`，自动配置 MVC 相关组件（DispatcherServlet、视图解析器等），无需手动配置；
  - 当引入 `spring-boot-starter-jdbc` 时，自动加载 `DataSourceAutoConfiguration`，自动配置数据源（只需在配置文件写 `spring.datasource` 相关属性即可）。
- **面试关键点**：这是 SpringBoot 与传统 Spring 最核心的区别，彻底解决了传统 Spring "配置繁琐"的问题。

**3. @ComponentScan**

- **核心作用**：扫描指定包下的 `@Component`、`@Controller`、`@Service`、`@Repository`、`@Configuration` 等注解，将这些类注册为 Spring Bean；
- **默认扫描范围**：`@SpringBootApplication` 中的 `@ComponentScan` 有默认规则——扫描当前注解所在类的包及其子包（即主类所在包）。比如主类 `com.weilengdeyu.BootApp`，则扫描 `com.weilengdeyu` 及其所有子包；
- **可通过属性扩展**：若需要扫描非默认包，可通过 `@SpringBootApplication(scanBasePackages = "com.other")` 或 `scanBasePackageClasses` 指定扫描范围；
- **排除规则**：默认排除 `TypeExcludeFilter` 和 `AutoConfigurationExcludeFilter`，避免扫描自动配置类（自动配置类由 `@EnableAutoConfiguration` 单独处理）；
- **示例问题**：若把 Controller 类放在 `com.other.controller` 下，主类在 `com.example` 下，不指定扫描范围则该 Controller 无法被扫描到，导致接口访问 404。

### 三、辅助元注解（面试可补充）

除了核心 3 个子注解，`@SpringBootApplication` 还包含以下元注解（用于定义注解本身的特性）：

- `@Target(ElementType.TYPE)`：限定注解只能用在类、接口、枚举上；
- `@Retention(RetentionPolicy.RUNTIME)`：注解保留到运行时，可通过反射获取；
- `@Documented`：生成 Javadoc 时包含该注解；
- `@Inherited`：子类可继承父类的该注解（仅针对类级别注解）。

### 总结

1. **核心三注解**：`@SpringBootApplication = @SpringBootConfiguration + @EnableAutoConfiguration + @ComponentScan`；
2. **各注解核心价值**：
   - `@SpringBootConfiguration`：标识配置类，支持 `@Bean` 定义自定义 Bean；
   - `@EnableAutoConfiguration`：核心，实现自动配置，减少手动配置；
   - `@ComponentScan`：扫描组件注解，将业务类纳入容器管理；
3. **面试延伸**：若禁用自动配置，可通过 `@SpringBootApplication(exclude = DataSourceAutoConfiguration.class)` 排除指定自动配置类；若需扩大扫描范围，可通过 `scanBasePackages` 属性调整。

---

<a id="17"></a>

## 17、SpringBoot 中如何实现 Bean 的延迟加载？@Lazy 注解的使用场景？

### 一、Bean 延迟加载的核心概念

首先明确：SpringBoot 中 Bean 默认是**饿汉式加载**——容器初始化（`refresh()` 阶段）时，所有单例 Bean 会被立即实例化并初始化；而延迟加载（懒加载）是指：Bean 不会在容器启动时创建，而是在**第一次被获取**（如 `context.getBean()`、被 `@Autowired` 注入使用）时才实例化。

### 二、SpringBoot 实现 Bean 延迟加载的方式

**1. 核心方式：@Lazy 注解（推荐）**

`@Lazy` 是 Spring 核心注解（非 SpringBoot 独有，但在 Boot 中用法一致），是实现延迟加载的标准方式，有两种使用场景：

**（1）作用于单个 Bean 定义**

直接在 `@Component`（`@Service` / `@Controller` / `@Repository`）或 `@Bean` 注解的类/方法上标注 `@Lazy`，标识该 Bean 为延迟加载。

```java
// 场景 1：业务类上标注
@Service
@Lazy   // 该 Service Bean 延迟加载，容器启动时不实例化
public class UserService {
    public UserService() {
        System.out.println("UserService 初始化");
    }
}

// 场景 2：配置类中 @Bean 方法上标注
@Configuration
public class BeanConfig {

    @Bean
    @Lazy   // 该 RestTemplate Bean 延迟加载
    public RestTemplate restTemplate() {
        return new RestTemplate();
    }
}
```

**（2）作用于依赖注入点**

在 `@Autowired` / `@Inject` 注入的字段/构造方法上标注 `@Lazy`，仅对当前注入的 Bean 生效（即使该 Bean 本身未标注 `@Lazy`）。

```java
@Controller
public class UserController {

    // 即使 UserService 未标注 @Lazy，此处注入时也会延迟加载
    @Autowired
    @Lazy
    private UserService userService;
}
```

**2. 全局配置方式（批量生效）**

SpringBoot 支持通过配置项全局设置单例 Bean 的默认加载方式为延迟加载（不推荐全局启用，易引发问题）：

```properties
# application.properties
# 全局开启单例 Bean 的延迟加载（默认 false）
spring.main.lazy-initialization=true
```

- 效果：所有未显式标注 `@Lazy(false)` 的单例 Bean 都会延迟加载；
- 例外：`@Lazy(false)` 可覆盖全局配置，强制该 Bean 立即加载。

### 三、@Lazy 的核心使用场景

**1. 优化容器启动速度（最常用）**

- 场景描述：应用 Bean 数量多、初始化耗时长（如大量第三方客户端、连接池初始化），启动时实例化所有 Bean 会导致启动时间过长；
- 解决方案：对非启动必需的 Bean 标注 `@Lazy`，减少启动时的实例化开销，加快应用启动；
- 示例：报表生成服务、大数据导出服务等非核心启动 Bean。

**2. 解决循环依赖问题**

- 场景描述：Spring 默认能解决单例 Bean 的字段注入循环依赖，但某些特殊场景（如构造方法注入循环依赖）仍会报错，`@Lazy` 可通过"延迟实例化"规避该问题；
- 示例：

```java
@Service
public class AService {
    private final BService bService;

    // 构造方法注入循环依赖，直接启动会报错；加 @Lazy 延迟加载 BService，解决循环依赖
    public AService(@Lazy BService bService) {
        this.bService = bService;
    }
}
```

**3. 按需加载资源密集型 Bean**

- 场景描述：某些 Bean 占用大量内存/连接资源，但只在低频场景使用（如定时任务、管理员操作）；
- 解决方案：标注 `@Lazy`，仅在实际使用时初始化，避免资源长期闲置。

**4. 条件化使用 Bean**

- 场景描述：Bean 的初始化依赖于其他动态条件（如配置项、环境变量），容器启动时条件未满足，但首次使用时条件已就绪；
- 解决方案：结合 `@Conditional` + `@Lazy`，确保 Bean 在条件满足时才实例化。

### 四、使用 @Lazy 的注意事项（面试加分点）

1. **仅对单例 Bean 生效**：`@Lazy` 只对单例（singleton）作用域 Bean 生效，原型（prototype）Bean 本身即延迟创建；
2. **启动时无法发现初始化异常**：延迟加载的 Bean 若存在初始化错误（如配置错误、依赖缺失），不会在容器启动时暴露，而是在首次使用时抛出异常，需注意测试覆盖；
3. **全局延迟加载的风险**：全局开启 `spring.main.lazy-initialization=true` 可能导致启动时遗漏部分 Bean 的初始化问题，且某些核心 Bean（如数据源、内嵌服务器）延迟加载会影响应用正常运行；
4. **@Lazy 的优先级**：局部 `@Lazy` 注解 > 全局配置，即 `@Lazy(false)` 可强制立即加载，覆盖全局延迟配置。

### 总结

1. **实现方式**：SpringBoot 中 Bean 延迟加载主要通过 `@Lazy` 注解（标注在 Bean 定义/注入点）实现，也可通过全局配置批量生效；
2. **核心场景**：① 优化容器启动速度；② 解决构造方法注入的循环依赖；③ 按需加载资源密集型 Bean；④ 条件化使用 Bean；
3. **关键注意**：`@Lazy` 仅对单例 Bean 生效，全局延迟加载需谨慎使用，且延迟加载会导致初始化异常延后暴露。

核心本质：`@Lazy` 通过改变 Bean 的实例化时机（从容器启动时推迟到首次使用时），平衡应用启动速度和资源占用，是 Spring 容器优化的重要手段。

---

<a id="18"></a>

## 18、SpringBoot 的 actuator 是什么？它能提供哪些监控指标？如何开启和自定义 actuator 端点？

### 一、SpringBoot Actuator 核心定义

Actuator 是 SpringBoot 提供的**运维监控核心模块**，直译是"执行器"，它通过暴露一系列 HTTP 或 JMX 端点（Endpoint），让开发者/运维人员能够实时监控和管理 SpringBoot 应用，比如查看应用健康状态、内存使用情况、Bean 列表、日志级别等。

核心价值：降低应用监控和运维的开发成本，标准化应用的可观测性能力，适配微服务架构下的监控需求。

### 二、Actuator 提供的核心监控指标/端点

Actuator 内置了数十个端点，分为核心端点（常用）和扩展端点（需额外依赖），以下是面试高频的核心端点及对应监控指标：

| 端点路径 | 作用（监控指标） | 是否默认开启 |
| --- | --- | --- |
| /actuator/health | 应用健康状态（核心）：基础状态（UP/DOWN/OUT_OF_SERVICE）、数据库/Redis 连通性、磁盘空间、自定义健康检查 | 是 |
| /actuator/info | 应用自定义信息（版本号、构建信息、Git 信息等） | 是 |
| /actuator/metrics | 核心性能指标：JVM 内存/GC/线程、HTTP 请求数/响应时间、数据源连接池状态 | 是 |
| /actuator/beans | 容器中所有 Bean 的信息（类型、作用域、依赖关系） | 否 |
| /actuator/env | 应用环境变量（配置属性、系统属性、环境变量） | 否 |
| /actuator/mappings | HTTP 接口映射（所有 Controller 的 URL 与处理方法映射） | 否 |
| /actuator/loggers | 日志配置：查看/动态修改日志级别（如临时将某个包日志改为 DEBUG） | 否 |
| /actuator/threaddump | 线程 Dump：所有线程的状态、堆栈信息（排查死锁/线程阻塞） | 否 |
| /actuator/heapdump | 堆内存 Dump 文件（分析内存泄漏） | 否 |
| /actuator/shutdown | 应用优雅关闭（危险操作） | 否 |

**补充说明**

1. `/health` 端点支持详细模式：默认只返回 UP/DOWN，开启详细模式后会展示所有健康检查项的状态（如数据库连接正常、Redis 连接异常）；
2. `metrics` 端点可查看具体指标：如 `/actuator/metrics/jvm.memory.used` 查看 JVM 已用内存，`/actuator/metrics/http.server.requests` 查看 HTTP 请求指标；
3. 扩展端点：如 `/actuator/prometheus`（需引入 `micrometer-registry-prometheus` 依赖），用于对接 Prometheus 监控系统。

### 三、如何开启 Actuator

**1. 引入依赖（第一步）**

SpringBoot 2.x 需手动引入 Actuator 依赖（1.x 内置）：

```xml
<!-- SpringBoot 2.x Actuator 核心依赖 -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

**2. 配置端点（application.yml）**

```yaml
management:
  endpoints:
    web:
      base-path: /actuator          # 1. 配置 Actuator 端点的基础路径（默认 /actuator，可自定义，如改为 /monitor）
      exposure:
        include: "*"                # 2. 暴露端点：* 表示所有，也可指定具体端点（如 health,metrics）
        exclude: shutdown           # 排除 shutdown 端点（默认关闭）
    enabled-by-default: true        # 3. 开启/关闭具体端点（默认开启）
  endpoint:
    health:
      enabled: true                 # 开启健康检查端点（默认开启）
      show-details: always          # 健康端点展示详细信息（默认 when_authorized，可选 never/always）
    shutdown:
      enabled: false                # 手动开启 shutdown 端点（默认关闭，生产环境禁用）
  health:
    redis:
      enabled: true                 # 按需开启/关闭某项健康检查
```

**3. 访问端点**

启动应用后，通过 HTTP 访问：

- 健康状态：`http://localhost:8080/actuator/health`
- 指标汇总：`http://localhost:8080/actuator/metrics`
- Bean 列表：`http://localhost:8080/actuator/beans`

### 四、Actuator 端点的自定义扩展

面试中常考察"如何自定义 Actuator 端点"，主要有两种方式：

**1. 自定义健康检查（最常用）**

实现 `HealthIndicator` 接口，添加自定义健康检查逻辑（如检查第三方服务连通性）：

```java
@Component
public class SmsHealthIndicator implements HealthIndicator {

    @Override
    public Health health() {
        // 模拟短信服务连接检查（实际场景：调用心跳接口、检查连接池等）
        boolean smsServiceAvailable = checkSmsService();
        if (smsServiceAvailable) {
            // 健康状态 UP，附带自定义信息
            return Health.up().withDetail("smsService", "available").build();
        }
        // 健康状态 DOWN，附带错误信息
        return Health.down().withDetail("smsService", "unreachable").build();
    }

    private boolean checkSmsService() {
        return true;   // 模拟可用
    }
}
```

访问 `/actuator/health` 时，会自动包含该自定义健康检查的结果。

**2. 自定义全新端点**

通过 `@Endpoint` 注解定义自定义端点（支持 HTTP/JMX 暴露），适用于监控业务指标（如订单数量、用户在线数）：

```java
@Component
@Endpoint(id = "orderMetrics")   // 端点 ID，访问路径 /actuator/orderMetrics
public class OrderMetricsEndpoint {

    // @ReadOperation：GET 请求访问该端点
    @ReadOperation
    public Map<String, Object> orderMetrics() {
        Map<String, Object> map = new HashMap<>();
        map.put("totalOrders", 1024);      // 总订单数
        map.put("completedOrders", 956);   // 已完成订单
        return map;
    }
}
```

配置文件中确保暴露该端点：

```yaml
management:
  endpoints:
    web:
      exposure:
        include: orderMetrics,health,metrics   # 包含自定义端点
```

访问 `http://localhost:8080/actuator/orderMetrics` 即可获取自定义指标。

### 五、生产环境注意事项（面试加分点）

1. **权限控制**：Actuator 端点包含敏感信息，生产环境需通过 Spring Security 做权限校验（如只允许内网访问、加认证）；
2. **按需暴露**：只暴露必要端点（如 health、metrics、prometheus），默认关闭 shutdown、heapdump 等危险端点；
3. **自定义路径与端口**：可通过 `management.server.port` 使用独立管理端口，避免与业务端口混用，便于网络隔离；
4. **敏感信息脱敏**：`/env`、`/configprops` 会暴露配置值，涉及密码等敏感信息需做脱敏处理。

### 总结

1. **核心定义**：Actuator 是 SpringBoot 内置的监控运维模块，通过端点暴露应用运行状态和指标，核心价值是标准化可观测性能力；
2. **核心端点**：health（健康检查）、info（应用信息）、metrics（性能指标）、env（环境变量）、loggers（日志级别）、threaddump（线程栈）、mappings（接口映射）等；
3. **开启配置**：引入 actuator 依赖，通过 management 配置项控制端点的开启和暴露；
4. **自定义扩展**：可实现 `HealthIndicator` 自定义健康检查，或通过 `@Endpoint` 定义全新业务端点。

核心本质：Actuator 标准化了 SpringBoot 应用的可观测性能力，让开发者无需重复造轮子，快速实现应用监控。

---

<a id="19"></a>

## 19、SpringBoot 中如何实现全局异常处理？@ControllerAdvice 和 @ExceptionHandler 的使用？

### 一、全局异常处理的核心背景

SpringBoot 中，若未做异常处理，接口抛出异常时会返回默认的错误页面/JSON（如 Whitelabel Error Page），既不友好也不符合接口标准化要求。全局异常处理的核心目标是：统一捕获所有 Controller 层抛出的异常，返回标准化的响应结果，避免重复的 try-catch 代码，提升代码整洁性。

传统方式是在每个 Controller 方法中加 try-catch，而 `@ControllerAdvice` + `@ExceptionHandler` 是 Spring 提供的"全局异常拦截"方案，可实现一处配置、全局生效。

### 二、全局异常处理的基础实现（核心步骤）

**1. 定义统一响应结果**

先定义标准化的返回体，确保异常响应和正常响应格式一致：

```java
@Data
public class Result<T> {
    private Integer code;    // 响应码：200 成功，500 系统异常，400 业务异常
    private String message;  // 响应消息
    private T data;          // 响应数据

    // 静态构造方法（简化使用）
    public static <T> Result<T> success(T data) {
        Result<T> r = new Result<>();
        r.setCode(200);
        r.setMessage("success");
        r.setData(data);
        return r;
    }

    public static <T> Result<T> error(Integer code, String message) {
        Result<T> r = new Result<>();
        r.setCode(code);
        r.setMessage(message);
        return r;
    }
}
```

**2. 编写全局异常处理器**

通过 `@ControllerAdvice` 标识全局异常处理类，`@ExceptionHandler` 标识处理特定异常的方法：

```java
@ControllerAdvice            // 核心注解：标识全局异常处理类
@ResponseBody                // 确保返回 JSON（若用 @RestControllerAdvice 可省略此注解）
public class GlobalExceptionHandler {

    // 1. 处理自定义业务异常（最常用）
    @ExceptionHandler(BusinessException.class)   // 捕获指定异常
    public Result<Void> handleBusinessException(BusinessException e) {
        // 返回业务异常提示
        return Result.error(400, e.getMessage());
    }

    // 2. 处理系统异常（如空指针、数组越界等）
    @ExceptionHandler(Exception.class)           // 捕获所有未被处理的异常（兜底）
    public Result<Void> handleException(Exception e) {
        // 打印异常堆栈，便于排查
        log.error("系统异常", e);
        // 返回通用系统异常提示
        return Result.error(500, "系统繁忙，请稍后重试");
    }

    // 3. 处理特定内置异常（如参数校验异常）
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public Result<Void> handleValidException(MethodArgumentNotValidException e) {
        String msg = e.getBindingResult().getFieldError().getDefaultMessage();
        return Result.error(400, msg);
    }
}
```

**3. 测试效果**

```java
@RestController
public class TestController {

    @GetMapping("/test")
    public String test(@RequestParam Integer id) {
        if (id < 0) {
            // 模拟业务异常
            throw new BusinessException("id 不能小于 0");
        }
        if (id == 1) {
            String str = null;
            str.length();   // 模拟系统异常：空指针
        }
        return "ok";
    }
}
```

访问 `http://localhost:8080/test?id=-1`，返回标准化 JSON：

```json
{"code": 400, "message": "id 不能小于 0", "data": null}
```

访问 `http://localhost:8080/test?id=1`，返回系统异常：

```json
{"code": 500, "message": "系统繁忙，请稍后重试", "data": null}
```

### 三、两个核心注解详解

**1. @ExceptionHandler 注解**

- **核心作用**：标注在方法上，指定该方法处理特定类型的异常，是"局部/全局异常处理"的核心；
- **方法参数**：必须包含要处理的异常类（如 `BusinessException e`），也可添加 `HttpServletRequest`、`HttpServletResponse` 等参数；
- **优先级**：精准匹配 > 父类匹配（如先匹配 NullPointerException，再匹配 Exception）。

**2. @ControllerAdvice 注解**

- **核心作用**：标识类为"全局控制器增强类"，配合 `@ExceptionHandler` 实现全局异常捕获；若无此注解，`@ExceptionHandler` 仅对当前 Controller 生效；
- **关键属性（面试加分）**：
  - `basePackages`：指定拦截的包（如 `basePackages = "com.example.controller"`），仅处理该包下 Controller 的异常；
  - `annotations`：指定拦截的注解（如 `annotations = RestController.class`），仅处理标注了该注解的 Controller；
  - `assignableTypes`：指定拦截的类（如 `assignableTypes = TestController.class`），仅处理特定 Controller。

**3. @RestControllerAdvice（简化版）**

`@RestControllerAdvice` = `@ControllerAdvice` + `@ResponseBody`，适合全 JSON 接口的场景，是目前最常用的写法。

```java
@RestControllerAdvice
public class GlobalExceptionHandler { ... }
```

### 四、进阶用法（面试延伸）

**1. 处理不同类型的异常返回不同结果**

可针对不同异常定制响应，比如处理 404 异常：

```java
@ExceptionHandler(NoHandlerFoundException.class)
public Result<Void> handleNotFound(NoHandlerFoundException e) {
    return Result.error(404, "请求路径不存在：" + e.getRequestURL());
}
```

需在配置文件开启 404 异常抛出：

```yaml
spring:
  mvc:
    throw-exception-if-no-handler-found: true
  web:
    resources:
      add-mappings: false   # 关闭静态资源映射，避免 404 被静态资源处理器拦截
```

**2. 全局异常处理的执行顺序**

若有多个 `@ControllerAdvice` 类，可通过 `@Order` 注解指定执行优先级（数值越小，优先级越高）：

```java
@ControllerAdvice
@Order(1)   // 优先执行
public class FirstExceptionHandler { ... }

@ControllerAdvice
@Order(2)   // 后执行
public class SecondExceptionHandler { ... }
```

**3. 结合 ResponseEntity 返回状态码**

```java
@ExceptionHandler(BusinessException.class)
public ResponseEntity<Result<Void>> handleBusinessException(BusinessException e) {
    // 返回 JSON + HTTP 400 状态码
    return new ResponseEntity<>(Result.error(400, e.getMessage()), HttpStatus.BAD_REQUEST);
}
```

### 总结

1. **核心实现**：SpringBoot 全局异常处理的核心是 `@ControllerAdvice`（全局增强）+ `@ExceptionHandler`（异常匹配），推荐使用 `@RestControllerAdvice` 简化 JSON 响应；
2. **注解作用**：
   - `@ExceptionHandler`：标注方法处理特定异常，支持精准匹配和兜底匹配；
   - `@ControllerAdvice`：将异常处理方法作用于所有 Controller，可通过属性限定拦截范围；
3. **最佳实践**：
   - 区分业务异常和系统异常，自定义业务异常类；
   - 返回标准化响应结果，便于前端统一处理；
   - 打印系统异常堆栈，便于问题排查，业务异常仅返回提示信息。

核心本质：全局异常处理通过 AOP 思想拦截 Controller 层异常，实现异常处理逻辑的统一管理，减少重复代码，提升接口的健壮性和友好性。

---

<a id="20"></a>

## 20、SpringBoot 整合 MyBatis 的步骤？如何配置多数据源？

### 一、SpringBoot 整合 MyBatis（单数据源）

单数据源是基础场景，核心流程为"引入依赖 → 配置数据源 → 配置 MyBatis → 编写 Mapper/XML → 测试"。

**1. 引入核心依赖（Maven）**

```xml
<!-- SpringBoot 数据源核心依赖 -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-jdbc</artifactId>
</dependency>

<!-- MyBatis 整合 SpringBoot 启动器 -->
<dependency>
    <groupId>org.mybatis.spring.boot</groupId>
    <artifactId>mybatis-spring-boot-starter</artifactId>
    <version>2.3.1</version>
</dependency>

<!-- MySQL 驱动 -->
<dependency>
    <groupId>com.mysql</groupId>
    <artifactId>mysql-connector-j</artifactId>
    <scope>runtime</scope>
</dependency>
```

**2. 配置数据源和 MyBatis（application.yml）**

```yaml
spring:
  datasource:
    # 数据源配置（HikariCP 默认）
    url: jdbc:mysql://localhost:3306/db1?useSSL=false&serverTimezone=Asia/Shanghai
    username: root
    password: 123456
    driver-class-name: com.mysql.cj.jdbc.Driver
    hikari:
      # HikariCP 连接池配置（可选，默认已有合理值）
      maximum-pool-size: 10        # 最大连接数
      minimum-idle: 5              # 最小空闲连接数
      connection-timeout: 30000    # 连接超时时间（ms）

# MyBatis 配置
mybatis:
  mapper-locations: classpath:mapper/**/*.xml   # Mapper XML 文件位置
  type-aliases-package: com.example.entity      # 实体类别名包（简化 XML 中的类型引用）
  configuration:
    map-underscore-to-camel-case: true          # 开启下划线转驼峰（如 user_name → userName）
    log-impl: org.apache.ibatis.logging.stdout.StdOutImpl   # 打印 SQL 日志（开发环境用）
```

**3. 编写实体类与 Mapper**

```java
public class User {
    private Long id;
    private String userName;   // 对应数据库 user_name
    private String password;
    // 省略 getter/setter
}
```

**（1）Mapper 接口（注解 / XML 两种方式）**

方式 1：注解式（简单 SQL）

```java
@Mapper   // 标识为 MyBatis Mapper（也可用 @MapperScan 统一扫描）
public interface UserMapper {

    @Select("SELECT * FROM user WHERE id = #{id}")
    User selectById(Long id);
}
```

方式 2：XML 式（复杂 SQL）

```java
@Mapper
public interface UserMapper {
    User selectById(Long id);
}
```

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
        "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.example.mapper.UserMapper">
    <select id="selectById" resultType="com.example.entity.User">
        SELECT * FROM user WHERE id = #{id}
    </select>
</mapper>
```

**（2）启动类添加 Mapper 扫描**

在 SpringBoot 主类上添加 `@MapperScan`，指定 Mapper 接口所在包（替代每个 Mapper 上的 `@Mapper`）：

```java
@SpringBootApplication
@MapperScan("com.example.mapper")   // 扫描 Mapper 接口所在包
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```

**4. 测试验证**

```java
@SpringBootTest
class UserMapperTest {

    @Autowired
    private UserMapper userMapper;

    @Test
    void testSelect() {
        User user = userMapper.selectById(1L);
        System.out.println(user);   // 打印查询结果，验证整合成功
    }
}
// 输出：User(id=1, userName=微冷的雨, password=123456)
```

### 二、SpringBoot + MyBatis 配置多数据源

多数据源的核心思路是：**为每个数据源单独配置 DataSource、SqlSessionFactory、SqlSessionTemplate，通过分包区分不同数据源的 Mapper**。以下以两个 MySQL 数据源（db1、db2）为例。

**1. 修改配置文件（application.yml）**

```yaml
spring:
  datasource:
    # 数据源 1：db1（主数据源）
    db1:
      url: jdbc:mysql://localhost:3306/db1?useSSL=false&serverTimezone=Asia/Shanghai
      username: root
      password: 123456
      driver-class-name: com.mysql.cj.jdbc.Driver
    # 数据源 2：db2
    db2:
      url: jdbc:mysql://localhost:3306/db2?useSSL=false&serverTimezone=Asia/Shanghai
      username: root
      password: 123456
      driver-class-name: com.mysql.cj.jdbc.Driver

# MyBatis 全局配置（可拆分到各数据源配置中）
mybatis:
  configuration:
    map-underscore-to-camel-case: true
```

**2. 分包管理 Mapper**

按数据源拆分 Mapper 包和 XML 文件，目录结构如下：

```
src/main/java/
└── com/example/
    └── mapper/
        ├── db1/        # 数据源 1 的 Mapper 接口
        └── db2/        # 数据源 2 的 Mapper 接口

src/main/resources/
└── mapper/
    ├── db1/            # 数据源 1 的 XML 文件
    └── db2/            # 数据源 2 的 XML 文件
```

**3. 配置数据源 1（db1）的核心配置类**

```java
@Configuration
// 扫描 db1 的 Mapper 接口，指定 sqlSessionTemplateRef 绑定该数据源的 SqlSessionTemplate
@MapperScan(basePackages = "com.example.mapper.db1",
            sqlSessionTemplateRef = "db1SqlSessionTemplate")
public class Db1DataSourceConfig {

    // 配置数据源 1
    @Bean(name = "db1DataSource")
    @Primary   // 标识为主数据源（多数据源必须指定一个主数据源）
    @ConfigurationProperties(prefix = "spring.datasource.db1")
    public DataSource db1DataSource() {
        return DataSourceBuilder.create().build();
    }

    // 配置 SqlSessionFactory（MyBatis 核心）
    @Bean(name = "db1SqlSessionFactory")
    @Primary
    public SqlSessionFactory db1SqlSessionFactory(@Qualifier("db1DataSource") DataSource dataSource) throws Exception {
        SqlSessionFactoryBean bean = new SqlSessionFactoryBean();
        bean.setDataSource(dataSource);
        // 指定 db1 的 Mapper XML 位置
        bean.setMapperLocations(new PathMatchingResourcePatternResolver()
                .getResources("classpath:mapper/db1/*.xml"));
        return bean.getObject();
    }

    // 配置 SqlSessionTemplate
    @Bean(name = "db1SqlSessionTemplate")
    @Primary
    public SqlSessionTemplate db1SqlSessionTemplate(@Qualifier("db1SqlSessionFactory") SqlSessionFactory factory) {
        return new SqlSessionTemplate(factory);
    }
}
```

**4. 配置数据源 2（db2）的核心配置类**

```java
@Configuration
@MapperScan(basePackages = "com.example.mapper.db2",
            sqlSessionTemplateRef = "db2SqlSessionTemplate")
public class Db2DataSourceConfig {

    @Bean(name = "db2DataSource")
    @ConfigurationProperties(prefix = "spring.datasource.db2")
    public DataSource db2DataSource() {
        return DataSourceBuilder.create().build();
    }

    @Bean(name = "db2SqlSessionFactory")
    public SqlSessionFactory db2SqlSessionFactory(@Qualifier("db2DataSource") DataSource dataSource) throws Exception {
        SqlSessionFactoryBean bean = new SqlSessionFactoryBean();
        bean.setDataSource(dataSource);
        bean.setMapperLocations(new PathMatchingResourcePatternResolver()
                .getResources("classpath:mapper/db2/*.xml"));
        return bean.getObject();
    }

    @Bean(name = "db2SqlSessionTemplate")
    public SqlSessionTemplate db2SqlSessionTemplate(@Qualifier("db2SqlSessionFactory") SqlSessionFactory factory) {
        return new SqlSessionTemplate(factory);
    }
}
```

**5. 测试多数据源**

分别调用不同数据源的 Mapper，验证数据隔离：

```java
@SpringBootTest
class MultiDataSourceTest {

    @Autowired
    private com.example.mapper.db1.UserMapper userMapper;    // 绑定 db1

    @Autowired
    private com.example.mapper.db2.OrderMapper orderMapper;  // 绑定 db2

    @Test
    void testMultiDataSource() {
        // 从 db1 查询用户
        User user = userMapper.selectById(1L);
        // 从 db2 查询订单
        Order order = orderMapper.selectById(1L);
        System.out.println("用户：" + user);
        System.out.println("订单：" + order);
    }
}
```

### 三、多数据源的关键注意点

1. **@Primary 注解**：多数据源必须指定一个主数据源（标注 `@Primary`），否则 Spring 无法确定默认数据源，会抛出 `NoUniqueBeanDefinitionException`；
2. **分包隔离**：多数据源的核心是通过 `@MapperScan` 的 `basePackages` 区分不同数据源的 Mapper，避免混淆；
3. **事务管理**：多数据源需为每个数据源配置独立的事务管理器（`DataSourceTransactionManager`），使用时通过 `@Transactional(transactionManager = "db1TransactionManager")` 指定。

```java
@Bean(name = "db1TransactionManager")
@Primary
public PlatformTransactionManager db1TransactionManager(@Qualifier("db1DataSource") DataSource dataSource) {
    return new DataSourceTransactionManager(dataSource);
}

// 在 Service 中指定事务管理器
@Transactional(transactionManager = "db1TransactionManager")
public void doSomething() { ... }
```

4. **连接池优化**：多数据源下需合理配置每个数据源的连接池大小，避免连接数过多导致数据库压力过大。

### 总结

1. **单数据源整合核心**：引入依赖 → 配置数据源/MyBatis → 编写 Mapper → `@MapperScan` 扫描接口 → 测试；
2. **多数据源配置核心**：
   - 配置文件拆分多数据源信息；
   - 分包管理不同数据源的 Mapper/XML；
   - 通过 `@MapperScan` 绑定 Mapper 包和对应数据源的 `SqlSessionTemplate`，并指定 `@Primary`；
3. **关键注意**：多数据源必须指定主数据源，事务管理需绑定对应数据源的事务管理器。

核心本质：SpringBoot 整合 MyBatis 是通过自动配置简化了传统 MyBatis 的 `SqlSessionFactory`、`SqlSessionTemplate`、`DataSource` 等组件的手动配置；多数据源则是通过拆分配置类，为不同 Mapper 绑定不同的数据源组件，实现数据隔离。

---


> （注：部分内容由豆包 AI 生成）