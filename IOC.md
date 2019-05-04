<a name='ClassPathXmlApplicationContext'>

## Start Spring

~~~
ClassPathXmlApplicationContext ac = new ClassPathXmlApplicationContext(configLocations);
~~~ 

## setConfiguration(configLocations)
AbstractRefreshableConfigApplicationContext.setConfigLocations()
~~~
			for (int i = 0; i < locations.length; i++) {
				this.configLocations[i] = resolvePath(locations[i]).trim();
			}
~~~
~~~
	protected String resolvePath(String path) {
		return getEnvironment().resolveRequiredPlaceholders(path);
	}
~~~
~~~
	protected ConfigurableEnvironment createEnvironment() {
		return new StandardEnvironment();
	}
~~~
Environment即spring的运行环境，其中两个关键方面为profiles和properties.
  - 设置profiles的方法
~~~
context.getEnvironment().setActiveProfiles()
~~~
或者在配置文件在配置spring.profiles.active属性
  - Property
environment.getProperty()中委派给propertyResolver来获取属性


## 重要的模板方法AbstractApplicationContext.refresh()定义了所有的启动过程

### prepareRefresh

*  首先初始化property sources，默认空实现
~~~
// Initialize any placeholder property sources in the context environment.
initPropertySources();
~~~

*  验证属性，通过PropertyResolver.setRequiredPropertites(String...)来添加需要验证的属性
~~~
getEnvironment().validateRequiredProperties();
~~~
~~~
this.propertyResolver.validateRequiredProperties();
~~~

### obtainFreshBeanFactory
 获得初始的beanfactory
~~~
ConfigurableListableBeanFactory beanFactory = obtainFreshBeanFactory();
~~~

 重要的方法在AbstractRefreshableApplicationContext.refreshBeanFactory()
~~~
if (hasBeanFactory()) {
			destroyBeans();
			closeBeanFactory();
		}
	//Create DefaultListableBeanFactory	
DefaultListableBeanFactory beanFactory = createBeanFactory();
			beanFactory.setSerializationId(getId());
			customizeBeanFactory(beanFactory);
			loadBeanDefinitions(beanFactory);
~~~

 * customizedBeanFactory()设置Bean的可重复定义性和是否允许循环引用，默认都为否。的代码如下
~~~
		if (this.allowBeanDefinitionOverriding != null) {
			beanFactory.setAllowBeanDefinitionOverriding(this.allowBeanDefinitionOverriding);
		}
		if (this.allowCircularReferences != null) {
			beanFactory.setAllowCircularReferences(this.allowCircularReferences);
		}
~~~

* loadBeanDefinitions()首先初始化一个XmlBeanDefinitionReader来读取Bean定义
~~~
		Resource[] configResources = getConfigResources();
		if (configResources != null) {
			reader.loadBeanDefinitions(configResources);
		}
		
		String[] configLocations = getConfigLocations();
		if (configLocations != null) {
			reader.loadBeanDefinitions(configLocations);
		}
~~~
AbstractBeanDefinitionReader.loadBeanDefinitions(String location, @Nullable Set<Resource> actualResources)
~~~
	Resource[] resources = ((ResourcePatternResolver) resourceLoader).getResources(location);
	int count = loadBeanDefinitions(resources);
~~~
最后在XmlBeanDefinitionReader.doLoadBeanDefinitions(InputSurce inputSource,Resource resource)借助DocumentLoader加载Bean
~~~
Document doc = doLoadDocument(inputSource, resource);
int count = registerBeanDefinitions(doc, resource);
~~~

DefaultDocumentLoader.loadDucument()的代码如下，可以看出通过工程模式来创建DocumentBuilder，然后用之来解析文件
~~~
	DocumentBuilderFactory factory = createDocumentBuilderFactory(validationMode, namespaceAware);
	DocumentBuilder builder = createDocumentBuilder(factory, entityResolver, errorHandler);
		return builder.parse(inputSource);
~~~

### prepareBeanFactory
~~~
beanFactory.ignoreDependencyInterface(EnvironmentAware.class);
beanFactory.registerResolvableDependency(BeanFactory.class, beanFactory);
~~~
### postProcessBeanFactory
空实现

### invokeBeanFactoryPostProcessors



