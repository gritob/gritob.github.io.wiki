### 1.Amqp依赖添加
使用maven，添加spring框架下的amqp依赖

>  `<dependency>`
> 
> 	`<groupId>org.springframework.amqp</groupId>`
> 
> 	`<artifactId>spring-rabbit</artifactId>`
> 
> 	`<version>1.6.7.RELEASE</version>`
> 
>  `</dependency>`

### 2.XML配置文件

2.1 公用配置

1）配置rabbit.properties公用属性

> `rabbit.connect.host=192.168.3.161`
> 
> `rabbit.connect.port=5672`
>                                      
> `rabbit.connect.username=guest`
> 
> `rabbit.connect.password=guest`
> 
> `rabbit.connect.channelCacheSize=10`

2）在WebContext.xml中配置json转换器

>
> 		<mvc:message-converters register-defaults="true">
>
> 			<!-- 将StringHttpMessageConverter的默认编码设为UTF-8 -->
>
> 			<bean class="org.springframework.http.converter.StringHttpMessageConverter">
>
> 				<constructor-arg value="UTF-8" />
>
> 			</bean>
>
> 			<!-- 将Jackson2HttpMessageConverter的默认格式化输出设为true -->
>
> 			<bean
>
> 			class="org.springframework.http.converter.json.MappingJackson2HttpMessageConverter">
>
> 				<property name="prettyPrint" value="true" />
>
> 			</bean>
>
> 		</mvc:message-converters>
>

注册messageConverter的javabean，使用spring提供的SimpleMessageConverter

`<bean id="messageConverter" class="org.springframework.amqp.support.converter.SimpleMessageConverter"/>`



