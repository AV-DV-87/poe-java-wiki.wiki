# Resources
* [Formation Proxibanque -> security branch](https://github.com/Elvynia/formation-proxibanque)
* [Spring Documentation](https://docs.spring.io/spring/docs/5.0.7.RELEASE/spring-framework-reference/)

# Configuration

## Preparation
Suppression de la configuration XML du context Spring : context-servlet.xml

## Web.xml
```XML
<servlet>
    	<servlet-name>proxibanque-context</servlet-name>
		<servlet-class>org.springframework.web.servlet.DispatcherServlet</servlet-class>
		<init-param>
			<param-name>contextClass</param-name>
			<param-value>org.springframework.web.context.support.AnnotationConfigWebApplicationContext
                        </param-value>
		</init-param>
		<init-param>
			<param-name>contextConfigLocation</param-name>
			<param-value>fr.gtm.project.proxibanque.config</param-value>
		</init-param>
		<load-on-startup>1</load-on-startup>
</servlet>
```

## MvcConfig class dans un package config

```JAVA
package fr.gtm.project.proxibanque.config;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.ComponentScan;
import org.springframework.context.annotation.Configuration;
import org.springframework.data.jpa.repository.config.EnableJpaRepositories;
import org.springframework.orm.jpa.JpaTransactionManager;
import org.springframework.orm.jpa.LocalContainerEntityManagerFactoryBean;
import org.springframework.transaction.PlatformTransactionManager;
import org.springframework.web.servlet.config.annotation.EnableWebMvc;
import org.springframework.web.servlet.view.InternalResourceViewResolver;
import org.springframework.web.servlet.view.JstlView;

@Configuration
@EnableWebMvc
@ComponentScan({ "fr.gtm.project.proxibanque.web",
		"fr.gtm.project.proxibanque.business" })
@EnableJpaRepositories("fr.gtm.project.proxibanque.dao")
public class MvcConfig {

	@Bean
	public InternalResourceViewResolver viewResolver() {
		final InternalResourceViewResolver vr = new InternalResourceViewResolver();
		vr.setPrefix("/WEB-INF/views/");
		vr.setSuffix(".jsp");
		vr.setViewClass(JstlView.class);
		return vr;
	}

	@Bean
	public LocalContainerEntityManagerFactoryBean entityManagerFactory() {
		final LocalContainerEntityManagerFactoryBean lcemfb = new LocalContainerEntityManagerFactoryBean();
		lcemfb.setPersistenceUnitName("proxibanque");
		return lcemfb;
	}

	@Bean
	public PlatformTransactionManager transactionManager() {
		final JpaTransactionManager tm = new JpaTransactionManager();
		tm.setEntityManagerFactory(this.entityManagerFactory().getObject());
		return tm;
	}
}
```

Annotations obligatoires de class

InternalViewResolver

LocalContainerEntityManagerFactoryBean : factory de factory de beans

PlatformTransactionManager 

## Annotations des Services et Component + SCOPES

@service--->Singleton par défaut

@Component--->@Scope("prototype")


