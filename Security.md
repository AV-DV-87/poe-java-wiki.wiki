## Cryptage de mots de passes
Utilisation de BCrypt car bonne intégration avec Spring

1. **Ajout des dépendances**

pom.xml
```XML
<dependency>
	<groupId>org.springframework.security</groupId>
	<artifactId>spring-security-config</artifactId>
	<version>5.0.6.RELEASE</version>
</dependency>
<dependency>
	<groupId>org.springframework.security</groupId>
	<artifactId>spring-security-taglibs</artifactId>
	<version>5.0.6.RELEASE</version>
</dependency>
```

2. **Création d'une classe de configuration**
SecurityConfig.java
```JAVA
package fr.gtm.project.proxibanque.config;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.authentication.AuthenticationProvider;
import org.springframework.security.authentication.dao.DaoAuthenticationProvider;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.config.annotation.web.configuration.WebSecurityConfigurerAdapter;
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
import org.springframework.security.crypto.password.PasswordEncoder;

import fr.gtm.project.proxibanque.business.AuthService;

@Configuration
@EnableWebSecurity
public class SecurityConfig extends WebSecurityConfigurerAdapter {

	@Autowired
	private AuthService authService;

        //definition du service utilisé pour authentification
	@Bean
	public AuthenticationProvider authenticationProvider() {
		final DaoAuthenticationProvider authProvider = new DaoAuthenticationProvider();
		authProvider.setUserDetailsService(this.authService);
		authProvider.setPasswordEncoder(this.passwordEncoder());
		return authProvider;
	}

        //CONFIG DES FILTRES HTML URL avec/sans Annotations
	@Override
	protected void configure(HttpSecurity http) throws Exception {
		http.authenticationProvider(this.authenticationProvider());
		http.authorizeRequests().antMatchers("/**").authenticated();
		http.authorizeRequests().antMatchers("/login").permitAll();
		http.formLogin();
		http.csrf().disable();
	}
        //Config de la méthode de cryptage du mot de passe
	@Bean
	public PasswordEncoder passwordEncoder() {
		return new BCryptPasswordEncoder();
	}
}
```

3. 