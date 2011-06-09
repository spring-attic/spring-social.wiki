The following steps will get you up and running with Spring Social in your web application. It assumes that you're familiar with Spring, Spring MVC, and Spring Java Configuration. It also assumes that you will be adding Spring Social to an existing Spring MVC application.

## 1. Add Spring Social Dependencies

Before you can use Spring Social, you must add the library and its required dependencies to your project.

### Core and Web Modules

First, add the core and web modules to your project:

    <dependency>
      <groupId>org.springframework.social</groupId>
      <artifactId>spring-social-core</artifactId>
      <version>${spring-social.version}</version>
    </dependency>
    
    <dependency>
      <groupId>org.springframework.social</groupId>
      <artifactId>spring-social-web</artifactId>
      <version>${spring-social.version}</version>
    </dependency>

### Provider Modules

Next, add the provider modules for the providers you wish to integrate into your application. Twitter and Facebook are shown as examples below:

    <dependency>
      <groupId>org.springframework.social</groupId>
      <artifactId>spring-social-twitter</artifactId>
      <version>${spring-social-twitter.version}</version>
    </dependency>
    
    <dependency>
      <groupId>org.springframework.social</groupId>
      <artifactId>spring-social-facebook</artifactId>
      <version>${spring-social-facebook.version}</version>
    </dependency>

### Spring Security Crypto Module (Optional)

If you're not already using Spring Security to secure your application, you'll need to add the standalone crypto module. This is required for encrypting credentials when persisting Connection data. If you're already using Spring Security, there nothing for you to do because the crypto library comes included.

    <dependency>
      <groupId>org.springframework.security</groupId>
      <artifactId>spring-security-crypto</artifactId>
      <version>${spring-security.version}</version>
    </dependency>


## 2. Configure Spring Social

import javax.inject.Inject;
import javax.inject.Provider;
import javax.sql.DataSource;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.context.annotation.Scope;
import org.springframework.context.annotation.ScopedProxyMode;
import org.springframework.core.env.Environment;
import org.springframework.security.crypto.encrypt.TextEncryptor;
import org.springframework.social.connect.Connection;
import org.springframework.social.connect.ConnectionFactory;
import org.springframework.social.connect.ConnectionFactoryLocator;
import org.springframework.social.connect.ConnectionRepository;
import org.springframework.social.connect.UsersConnectionRepository;
import org.springframework.social.connect.jdbc.JdbcUsersConnectionRepository;
import org.springframework.social.connect.signin.web.ProviderSignInController;
import org.springframework.social.connect.support.ConnectionFactoryRegistry;
import org.springframework.social.connect.web.ConnectController;
import org.springframework.social.facebook.api.Facebook;
import org.springframework.social.facebook.connect.FacebookConnectionFactory;
import org.springframework.social.linkedin.connect.LinkedInConnectionFactory;
import org.springframework.social.tripit.connect.TripItConnectionFactory;
import org.springframework.social.twitter.api.Twitter;
import org.springframework.social.twitter.api.impl.TwitterTemplate;
import org.springframework.social.twitter.connect.TwitterConnectionFactory;

import com.springsource.greenhouse.account.Account;
import com.springsource.greenhouse.account.AccountRepository;
import com.springsource.greenhouse.account.AccountUtils;
import com.springsource.greenhouse.connect.AccountSignInService;
import com.springsource.greenhouse.connect.FacebookConnectInterceptor;
import com.springsource.greenhouse.connect.TwitterConnectInterceptor;
import com.springsource.greenhouse.members.ProfilePictureService;

/**
 * Spring Social Configuration.
 * @author Keith Donald
 */
@Configuration
public class SocialConfig {

	@Inject
	private DataSource dataSource;
	
	@Inject
	private TextEncryptor textEncryptor;

	@Inject
	private Environment environment;
	
	/**
	 * The locator for SaaS provider connection factories.
	 * When support for a new provider is added to the application, simply register the corresponding {@link ConnectionFactory} here.
	 * The current Environment is used to lookup the credentials assigned to the Greenhouse application by each provider during application registration.
	 */
	@Bean
	public ConnectionFactoryLocator connectionFactoryLocator() {
		ConnectionFactoryRegistry registry = new ConnectionFactoryRegistry();
		registry.addConnectionFactory(new TwitterConnectionFactory(environment.getProperty("twitter.consumerKey"), environment.getProperty("twitter.consumerSecret")));
		registry.addConnectionFactory(new FacebookConnectionFactory(environment.getProperty("facebook.appId"), environment.getProperty("facebook.appSecret")));
		return registry;
	}
	
	/**
	 * The shared store for users' connection information.
	 * Uses a RDBMS-based store accessed with Spring's JdbcTemplate.
	 * The returned repository encrypts the data using the configured {@link TextEncryptor}.
	 */
	@Bean
	public UsersConnectionRepository usersConnectionRepository() {
		return new JdbcUsersConnectionRepository(dataSource, connectionFactoryLocator(), textEncryptor);
	}

	/**
	 * A request-scoped bean that provides the data access interface to the current user's connections
	 * Note this bean is not a scoped-proxy, so it is NOT instantiated at application startup and may only be obtained in the context of a web request.
	 * This is achieved by injecting a reference to javax.inject.Provider&lt;ConnectionRepository&gt; into other objects that need a {@link ConnectionRepository}.
	 */
	@Bean
	@Scope(value="request")
	public ConnectionRepository connectionRepository(@Value("#{request.userPrincipal}") Principal user) {
		return usersConnectionRepository().createConnectionRepository(user.getName());
	}

	/**
	 * A request-scoped bean representing the API binding to Facebook for the current user.
	 * Note this bean is not a scoped-proxy, so it is NOT instantiated at application startup and may only be obtained in the context of a web request.
	 * This is achieved by injecting a reference to javax.inject.Provider&lt;Facebook&gt; into other objects.
	 * Returns null if the current user is not connected to Facebook.
	 */
	@Bean
	@Scope(value="request")	
	public Facebook facebook() {
		Connection<Facebook> connection = connectionRepository().findPrimaryConnectionToApi(Facebook.class);
		return connection != null ? connection.getApi() : null;
	}

	/**
	 * A proxy to the request-scoped API binding to Twitter for the current user.
	 * Since it is a scoped-proxy, references to this bean MAY be injected at application startup time.
	 * The target is an authorized {@link Twitter} instance if the current user has connected his or her account with a Twitter account.
	 * Otherwise, the target is a new TwitterTemplate that can invoke operations that do not require authorization.
	 */
	@Bean
	@Scope(value="request", proxyMode=ScopedProxyMode.INTERFACES)	
	public Twitter twitter() {
		Connection<Twitter> connection = connectionRepository().findPrimaryConnectionToApi(Twitter.class);
		return connection != null ? connection.getApi() : new TwitterTemplate();
	}

	/**
	 * The Spring MVC Controller that coordinates connections to service providers on behalf of users.
	 * @param connectionRepositoryProvider needed to persist new connections
	 * @param profilePictureService needed by the {@link FacebookConnectInterceptor} to make the user's Facebook profile picture their Greenhouse profile picture.
	 */
	@Bean
	public ConnectController connectController(Provider<ConnectionRepository> connectionRepositoryProvidere) {
		ConnectController controller = new ConnectController(getSecureUrl(), connectionFactoryLocator(), connectionRepositoryProvider);
		return controller;
	}

	/**
	 * The Spring MVC Controller that coordinates "sign-in with {provider}" attempts.
	 * @param connectionFactoryLocatorProvider needed to create connections and restore them from their persistent form.
	 * @param connectionRepositoryProvider needed to persist new connections
	 */
	@Bean
	public ProviderSignInController providerSignInController(Provider<ConnectionFactoryLocator> connectionFactoryLocatorProvider, Provider<ConnectionRepository> connectionRepositoryProvider,
			AccountRepository accountRepository) {
		return new ProviderSignInController(getSecureUrl(), connectionFactoryLocatorProvider, usersConnectionRepository(), connectionRepositoryProvider,
				new AccountSignInService(accountRepository));
	}
	
	// internal helpers
	
	private String getSecureUrl() {
		return environment.getProperty("application.secureUrl");
	}
	
}

## 3. Create Provider Connection Views 

TODO (e.g., connect/twitterConnect.jsp and connect/twitterConnected.jsp)

## 4. Consume Provider APIs

TODO

## 5. Enjoy using Spring Social!

Refer to the [reference documentation](http://static.springsource.org/spring-social/docs/1.0.x/reference/html/index.html) for more details on using Spring Social.









