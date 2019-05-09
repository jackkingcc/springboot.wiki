# Spring Boot

## 总入口，借助静态方法来启功程序
~~~ 
SpringApplication.run(class<?>,args)
~~~
创建SpringApplication
~~~
SpringApplication(ResourceLoader resourceLoader, Class<?>... primarySources){
this.primarySources = new LinkedHashSet<>(Arrays.asList(primarySources));
		this.webApplicationType = WebApplicationType.deduceFromClasspath();
		setInitializers((Collection) getSpringFactoriesInstances(
				ApplicationContextInitializer.class));
		setListeners((Collection) getSpringFactoriesInstances(ApplicationListener.class));
		this.mainApplicationClass = deduceMainApplicationClass();
}
~~~

### WebApplicationType
标记应用类型，分为
- NONE: 非web类型
- SERVLET：基于servlet的web应用
- REACTIVE： reactive web应用

### getSpringFactoriesInstances
在META-INF目录下的配置文件spring.factories中查找所有的配置类

### deduceMainApplicationClass

## 创建SpringApplication后，启动
~~~
Springapplication.run()
~~~
## 获取SpringApplicationRunListener
通过getSpringFactoriesInstances的方式来获取所有配置的run listener，并调用linsterner.starting方法启动
~~~
SpringApplicationRunListeners listeners = getRunListeners(args);
		listeners.starting();
~~~
主要的SpringApplicationRunListener列表
- EventPublishingRunListener
~~~
	public void starting() {
		this.initialMulticaster.multicastEvent(
				new ApplicationStartingEvent(this.application, this.args));
	}
~~~
SimpleApplicationEventMulticaster.mulcastEvent(ApplicationEvent event,ResolvableType eventType)的代码
~~~
ResolvableType type = (eventType != null ? eventType : resolveDefaultEventType(event));
for (final ApplicationListener<?> listener : getApplicationListeners(event, type)) {
	Executor executor = getTaskExecutor();
	if (executor != null) {
		executor.execute(() -> invokeListener(listener, event));
	}
	else {
		invokeListener(listener, event);
	}
}
~~~
getApplicationListeners获取所有符合给定event type的application listener
~~~
retriever = new ListenerRetriever(true);
Collection<ApplicationListener<?>> listeners =
		retrieveApplicationListeners(eventType, sourceType, retriever);
this.retrieverCache.put(cacheKey, retriever);
return listeners;
~~~
默认的ListenerRetriever来获取所有的applicationListener,ListenerRetriever在EventPublishingRunListener的构造函数被调用时加载了springApplication的listener
~~~
this.initialMulticaster = new SimpleApplicationEventMulticaster();
for (ApplicationListener<?> listener : application.getListeners()) {
	this.initialMulticaster.addApplicationListener(listener);
}
~~~
supportsEvent(ApplicationListener<?> listener, ResolvableType eventType, Class<?> sourceType)来判断该listenser是不是支持该event. 可以看到listener会被强制适配为GenericApplicationListener。
~~~
GenericApplicationListener smartListener = (listener instanceof GenericApplicationListener ?
		(GenericApplicationListener) listener : new GenericApplicationListenerAdapter(listener));
return (smartListener.supportsEventType(eventType) && smartListener.supportsSourceType(sourceType));
~~~
适配器GenericApplicationListenerAdapter中的supportsEventType方法，此时listener为SmartApplicationListener
~~~
if (this.delegate instanceof SmartApplicationListener) {
	Class<? extends ApplicationEvent> eventClass = (Class<? extends ApplicationEvent>) eventType.resolve();
	return (eventClass != null && ((SmartApplicationListener) this.delegate).supportsEventType(eventClass));
}
else {
	return (this.declaredEventType == null || this.declaredEventType.isAssignableFrom(eventType));
}
~~~
- 
