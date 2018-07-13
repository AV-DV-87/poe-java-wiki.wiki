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
Ne pas oublier d'importer cette config dans la classe de configuration générale de Spring : @Import({ SecurityConfig.class })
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

3. **Création d'un service d'authentification** 

```JAVA
package fr.gtm.project.proxibanque.business;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.security.core.userdetails.UserDetailsService;
import org.springframework.security.core.userdetails.UsernameNotFoundException;
import org.springframework.stereotype.Service;

import fr.gtm.project.proxibanque.dao.AdvisorDao;

@Service
public class AuthService implements UserDetailsService {

	@Autowired
	private AdvisorDao repo;
        //Methode permettant l'appel à la DAO pour verification du username ou du champs voulu
	@Override
	public UserDetails loadUserByUsername(String username)
			throws UsernameNotFoundException {
		return this.repo.findOneByLogin(username);
	}

}
```


4. **Lien avec l'entité : implémentation de UserDetails de SecurityCore**

Implementation de UserDetails dans la classe entité concerné :
```JAVA
        @Override
	@Transient
	public Collection<GrantedAuthority> getAuthorities() {
		return new ArrayList<GrantedAuthority>();
	}

	@Transient
	@Override
	public String getUsername() {
		return this.login;
	}

	@Transient
	@Override
	public boolean isAccountNonExpired() {
		return true;
	}

	@Transient
	@Override
	public boolean isAccountNonLocked() {
		return true;
	}

	@Transient
	@Override
	public boolean isCredentialsNonExpired() {
		return true;
	}

	@Transient
	@Override
	public boolean isEnabled() {
		return true;
	}
```
