The following steps will get you up and running with Spring Social in your web application. It assumes that you're familiar with Spring, Spring MVC, and Spring Java Configuration. It also assumes that you will be adding Spring Social to an existing Spring MVC application.

## 1. Add Spring Social Dependencies

### Spring Social Core and Web Modules

    <dependency>
      <groupId>org.springframework.social</groupId>
      <artifactId>spring-social-core</artifactId>
      <version>${org.springframework.social-version}</version>
    </dependency>
    
    <dependency>
      <groupId>org.springframework.social</groupId>
      <artifactId>spring-social-web</artifactId>
      <version>${org.springframework.social-version}</version>
    </dependency>

### Spring Social Provider Modules
Choose the service provider modules that you want your application to connect with. (The Twitter and Facebook modules are shown here).

    <dependency>
      <groupId>org.springframework.social</groupId>
      <artifactId>spring-social-twitter</artifactId>
      <version>${org.springframework.social-twitter-version}</version>
    </dependency>
    
    <dependency>
      <groupId>org.springframework.social</groupId>
      <artifactId>spring-social-facebook</artifactId>
      <version>${org.springframework.social-facebook-version}</version>
    </dependency>

### Spring Security Core
Required for encrypting connection details as they are persisted.

    <dependency>
      <groupId>org.springframework.security</groupId>
      <artifactId>spring-security-core</artifactId>
      <version>3.1.0.RC2</version>
    </dependency>

### Commons Codec
Commons Codec is a required dependency when working with OAuth 1-based service providers (such as Twitter, LinkedIn, and TripIt). It is optional for OAuth 2-based providers (Facebook, GitHub, Gowalla).

    <dependency>
      <groupId>commons-codec</groupId>
      <artifactId>commons-codec</artifactId>
      <version>1.5</version>
    </dependency>


## 2. Configure Spring Social Beans

### ConnectController

	@Bean
	public ConnectController connectController(Provider<ConnectionRepository> connectionRepositoryProvider, ProfilePictureService profilePictureService) {
	   return new ConnectController(getSecureUrl(), connectionFactoryLocator(), connectionRepositoryProvider);
	}

### Connection Factory Registry and Provider Connection Factories
	@Bean
	public ConnectionFactoryLocator connectionFactoryLocator() {
	   ConnectionFactoryRegistry registry = new ConnectionFactoryRegistry();
	   registry.addConnectionFactory(new TwitterConnectionFactory(environment.getProperty("twitter.consumerKey"), environment.getProperty("twitter.consumerSecret")));
	   registry.addConnectionFactory(new FacebookConnectionFactory(environment.getProperty("facebook.appId"), environment.getProperty("facebook.appSecret")));
	   return registry;
	}


### Connection Repository

	@Bean
	public UsersConnectionRepository usersConnectionRepository() {
	   return new JdbcUsersConnectionRepository(dataSource, connectionFactoryLocator(), textEncryptor);
	}
    
	@Bean
	@Scope(value="request")
	public ConnectionRepository connectionRepository() {
	   Account account = AccountUtils.getCurrentAccount();
	   if (account == null) {
	      throw new IllegalStateException("Unable to get a ConnectionRepository: no user signed in");
	   }
	   return usersConnectionRepository().createConnectionRepository(account.getName());
	}	

## 3. Create Provider Connection Views 

TODO (e.g., connect/twitterConnect.jsp and connect/twitterConnected.jsp)

## 4. Consume Provider APIs

TODO

## 5. Enjoy using Spring Social!

Refer to the [reference documentation](http://static.springsource.org/spring-social/docs/1.0.x/reference/html/index.html) for more details on using Spring Social.
















