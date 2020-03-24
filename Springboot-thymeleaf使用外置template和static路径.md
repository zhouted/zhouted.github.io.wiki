Springboot开发的web项目打jar包部署时，如果希望template模板及static文件(js/css/img等)能单独更新，可以用下面的方法把它们从jar包分离出来。
## 工程目录结构调整
把static和template移到resources之外，比如和java目录平级。
```text
├─src
│  ├─main
│  │  ├─java
│  │  ├─resources
│  │  ├─static
│  │  └─templates
│  └─test
```
## 在 application.properties 分别指定static和template的位置
```ini
spring.mvc.static-path-pattern=/static/**
spring.resources.static-locations=file:/pathto/yourproject/src/main/static/
spring.thymeleaf.prefix=file:/pathto/yourproject/src/main/templates/
#spring.thymeleaf.cache=false
```
## html模板里引用static文件的方式
```html
<link rel="stylesheet" th:href="@{/static/subpath/afile.css}" />
<script th:src="@{/static/subpath/afile.js}"></script>
<img th:src="@{/static/subpath/afile.png}"/>
```

## 附1：content-path 相关处理
### 配置项
```ini
server.servlet.context-path=/myweb
```
### 在js里获取contentPath
```js
<script th:inline="javascript">
  var contextPath = /*[[${#request.contextPath}]]*/'';
</script>
```
注：在html模板里使用th:href或th:src时带"@"符号会自动处理contentPath

## 附件2：为thymeleaf模板设置全局静态变量
以配置第三方库路径为例
### 配置项
```ini
basepath.lib=https://cdnjs.cloudflare.com/ajax/
```
### 配置 ThymeleafViewResolver
```java
@Resource
private Environment env; //环境变量

@Resource
private void configureThymeleafStaticVars(ThymeleafViewResolver viewResolver) {
  if(viewResolver != null) {
    Map<String, Object> vars = new HashMap<>();
    vars.put("libBasePath", env.getProperty("basepath.lib"));//静态库配置
    viewResolver.setStaticVariables(vars);
  }
}
```
### 使用libBasePath引入第三方库(比如vue.js)
```html
<script th:src="${libBasePath}+'libs/vue/2.6.10/vue.js'"></script>
```