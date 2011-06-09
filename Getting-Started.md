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
	import org.springframework.social.twitter.api.Twitter;
	import org.springframework.social.twitter.api.impl.TwitterTemplate;
	import org.springframework.social.twitter.connect.TwitterConnectionFactory;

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
		 * When a new provider is added to the app, register its {@link ConnectionFactory} here.
		 */
		@Bean
		public ConnectionFactoryLocator connectionFactoryLocator() {
			ConnectionFactoryRegistry registry = new ConnectionFactoryRegistry();
			registry.addConnectionFactory(new TwitterConnectionFactory(environment.getProperty("twitter.consumerKey"),
                    environment.getProperty("twitter.consumerSecret")));
			registry.addConnectionFactory(new FacebookConnectionFactory(environment.getProperty("facebook.appId"),
                    environment.getProperty("facebook.appSecret")));
			return registry;
		}
	
		/**
		 * The shared store for users' connection information.
		 */
		@Bean
		public UsersConnectionRepository usersConnectionRepository() {
			return new JdbcUsersConnectionRepository(dataSource, connectionFactoryLocator(), textEncryptor);
		}

		/**
		 * A request-scoped bean that provides access to the current user's connections
		 */
		@Bean
		@Scope(value="request")
		public ConnectionRepository connectionRepository(@Value("#{request.userPrincipal}") Principal user) {
			return usersConnectionRepository().createConnectionRepository(user.getName());
		}

		/**
		 * A request-scoped bean representing the primary Facebook binding for the current user.
		 */
		@Bean
		@Scope(value="request")	
		public Facebook facebook() {
			Connection<Facebook> connection = connectionRepository().findPrimaryConnectionToApi(Facebook.class);
			return connection != null ? connection.getApi() : null;
		}

		/**
		 * A proxy to the request-scoped Twitter binding for the current user.
		@Bean
		@Scope(value="request", proxyMode=ScopedProxyMode.INTERFACES)	
		public Twitter twitter() {
			Connection<Twitter> connection = connectionRepository().findPrimaryConnectionToApi(Twitter.class);
			return connection != null ? connection.getApi() : new TwitterTemplate();
		}

		/**
		 * The Spring MVC Controller that coordinates connections to providers on behalf of users.
		 */
		@Bean
		public ConnectController connectController(Provider<ConnectionRepository> connectionRepositoryProvidere) {
			ConnectController controller = new ConnectController(getSecureUrl(), connectionFactoryLocator(), connectionRepositoryProvider);
			return controller;
		}

		/**
		 * The Spring MVC Controller that coordinates "sign-in with {provider}" attempts.
		 */
		@Bean
		public ProviderSignInController providerSignInController(Provider<ConnectionFactoryLocator> connectionFactoryLocatorProvider, Provider<ConnectionRepository> connectionRepositoryProvider,
				AccountRepository myAccountDao) {
			return new ProviderSignInController(getSecureUrl(), connectionFactoryLocatorProvider, usersConnectionRepository(), connectionRepositoryProvider,
					new MyAccountSignInService(myAccountDao));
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









