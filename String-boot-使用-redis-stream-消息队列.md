
标签： java redis stream

---
## 依赖
```xml
<dependency>
	<groupId>org.springframework.boot</groupId>
	<artifactId>spring-boot-starter-data-redis</artifactId>
</dependency>
<dependency>
	<groupId>org.springframework.data</groupId>
	<artifactId>spring-data-redis</artifactId>
</dependency>
```
## 实体class SampleObj 
```java
@Data
@AllArgsConstructor
@NoArgsConstructor
public class SampleObj {
    String name;
    ......
}
```
## 发消息
```java
@Service
@Slf4j
public class SampleService {
    @Autowired
    private RedisTemplate<String, String> redisTemplate;

    public RecordId produce(String streamKey, SampleObj obj ){
        ObjectRecord<String, SampleObj> record = StreamRecords.newRecord().ofObject(obj).withStreamKey(streamKey);
        RecordId recordId = this.redisTemplate.opsForStream().add(record);
        if (Objects.isNull(recordId)) {
            log.info("error sending {} event: {}", streamKey, obj);
            return null;
        }
        return recordId;
    }
}
```
## 配置class SampleRedisConfig
```java
@Configuration
@Slf4j
public class SampleRedisConfig {
    @Bean(initMethod = "start", destroyMethod = "stop")
    public StreamMessageListenerContainer<String, ObjectRecord<String, SampleObj>> streamMessageListenerContainer(
            RedisConnectionFactory connectionFactory
    ) {
        StreamMessageListenerContainer.StreamMessageListenerContainerOptions<String,
                ObjectRecord<String, SampleObj>> options = StreamMessageListenerContainer
                .StreamMessageListenerContainerOptions
                .builder()
                .pollTimeout(Duration.ofMillis(100))
                .targetType(SampleObj.class)
                .build();

        StreamMessageListenerContainer<String, ObjectRecord<String, SampleObj>> container =
                StreamMessageListenerContainer.create(connectionFactory, options);
        return container;
    }
}
```
## 监听器 class AStreamListener
```java
@Slf4j
@Service
public class AStreamListener implements StreamListener<String, ObjectRecord<String, SampleObj>>{
    private String streamKey = "stream_a";
    @Autowired
    private RedisTemplate<String, String> redisTemplate;
    @Autowired
    StreamMessageListenerContainer<String, ObjectRecord<String, SampleObj>> streamMessageListenerContainer;

    @PostConstruct
    public void init(){
        Subscription receive = streamMessageListenerContainer.receive(StreamOffset.create(streamKey, ReadOffset.latest()), this);
        log.info("register listener: {} {}", streamKey, receive);
    }

    @Override
    public void onMessage(ObjectRecord<String, SampleObj> message) {
        try {
            RecordId messageId = message.getId();
            SampleObj obj = message.getValue();
            log.info("收到消息：messageId={}, stream={}, body={}", messageId, streamKey, obj);
        }catch (Exception e){
            e.printStackTrace();
        }finally {
            this.redisTemplate.opsForStream().delete(message);
        }
    }
}
```
