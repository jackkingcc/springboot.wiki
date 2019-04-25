<a name='ClassPathXmlApplicationContext'>

## Start Spring

~~~
ClassPathXmlApplicationContext ac = new ClassPathXmlApplicationContext(configLocation);
~~~ 

重要的模板方法AbstractApplicationContext.refresh()定义了所有的启动过程

### prepareRefresh

首先初始化property sources，默认空实现
~~~
// Initialize any placeholder property sources in the context environment.
initPropertySources();
~~~

验证属性，通过PropertyResolver.setRequiredPropertites(String...)来添加需要验证的属性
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
DefaultListableBeanFactory beanFactory = createBeanFactory();
			beanFactory.setSerializationId(getId());
			customizeBeanFactory(beanFactory);
			loadBeanDefinitions(beanFactory);
~~~

