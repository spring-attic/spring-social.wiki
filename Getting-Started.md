The following steps will get you up and running with Spring Social in your web application. It assumes that you're familiar with Spring, Spring MVC, and Spring Java Configuration. It also assumes that you will be adding Spring Social to an existing Spring MVC application.

## 1. Add Spring Social Dependencies

Before you can use Spring Social, you must add the library and its required dependencies to your project.

### Core and Web Modules

First, add the core and web modules to your project:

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

### Provider Modules

Next, add the provider modules for the providers you wish to integrate into your application. Twitter and Facebook are shown as examples below:

    <dependency>
      <groupId>org.springframework.social</groupId>
      <artifactId>spring-social-twitter</artifactId>
      <version>${org.springframework.social.twitter-version}</version>
    </dependency>
    
    <dependency>
      <groupId>org.springframework.social</groupId>
      <artifactId>spring-social-facebook</artifactId>
      <version>${org.springframework.social.facebook-version}</version>
    </dependency>

### Spring Security Core Module

Next, add the Spring Security Core module. This is required for encrypting connection credentials when persisting them to a ConnectionRepository. Version 3.1 or > is required.

    <dependency>
      <groupId>org.springframework.security</groupId>
      <artifactId>spring-security-core</artifactId>
      <version>3.1.0.RC2</version>
    </dependency>

### Apache Commons Codec Module (OAuth 1 only)

If you will be working with OAuth1 providers, such as Twitter, LinkedIn, and TripIt, add Commons Codec:

    <dependency>
      <groupId>commons-codec</groupId>
      <artifactId>commons-codec</artifactId>
      <version>1.5</version>
    </dependency>

## 2. Configure Spring Social Beans

### ConnectController

	@Bean
	public ConnectController connectController(Provider<ConnectionRepository> connectionRepositoryProvider) {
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
	public ConnectionRepository connectionRepository(@Value("#{request.userPrincipal}") Principal user) {
	   return usersConnectionRepository().createConnectionRepository(user.getName());
	}	

## 3. Create Provider Connection Views 

TODO (e.g., connect/twitterConnect.jsp and connect/twitterConnected.jsp)

## 4. Consume Provider APIs

TODO

## 5. Enjoy using Spring Social!

Refer to the [reference documentation](http://static.springsource.org/spring-social/docs/1.0.x/reference/html/index.html) for more details on using Spring Social.
















