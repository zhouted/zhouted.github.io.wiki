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