# Springboot集成redis可以实现三个目标：
1. 缓存
2. 集中存储session
3. Pub/Sub消息队列

## pom和properties配置
```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-data-redis</artifactId>
</dependency>
<dependency>
  <groupId>org.springframework.session</groupId>
  <artifactId>spring-session-data-redis</artifactId>
</dependency>
```
```ini
#spring.data.redis.repositories.enabled=false
spring.cache.type=redis
# 用redis存储session
spring.session.store-type=redis
spring.session.redis.namespace=myproject:session
spring.redis.host=localhost
spring.redis.port=6379
spring.redis.password=
```

## 启动类加@EnableCaching 启用缓存
```java
@SpringBootApplication
@EnableCaching
public class Application {
  public static void main(String[] args) {
    SpringApplication.run(Application.class, args);
  }
}
```

## 声明消息队列所需的@Bean messageListenerContainer 
```java
@Configuration
public class RedisConfig {
  @Bean
  public RedisMessageListenerContainer messageListenerContainer(RedisConnectionFactory connectionFactory) {
    RedisMessageListenerContainer container = new RedisMessageListenerContainer();
    container.setConnectionFactory(connectionFactory);
    return container;
  }
}
```
