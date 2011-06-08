Spring Social is an extension to the Spring Framework that can be used to develop applications that interact with Software-as-a-Service (SaaS) providers such as Twitter and Facebook on behalf of its users.

Many service providers expose a REST API through which applications may perform actions and access user data. But in order to use the API, the application must be authenticated with the service provider and authorized by the user to access the service on their behalf. At its core, Spring Social negotiates an application's authentication and authorization with a service provider. 

This guide will reference code from the Spring Social Showcase example. You're encouraged to review the code in Spring Social Showcase as you read this guide.

# What's required

To use Spring Social in your project, you'll need to start by adding a couple of basic dependencies:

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

The spring-social-core module is the primary dependency you'll need for working with Spring Social. It provides essential connection management support needed for working with any service provider.

Although you could stop with the core module and write your own code for coordinating authorization between your application and a service provider, with the spring-social-web module you won't need to. The spring-social-web module provides (among other things) a Spring MVC controller for coordinating the authorization process.

In addition to Spring Social's core and web modules, there are also a handful of provider-specific modules that come with the support necessary to create connections with a provider and consume its REST API:

* spring-social-facebook
* spring-social-twitter
* spring-social-linkedin
* spring-social-tripit
* spring-social-github
* spring-social-gowalla

These are all optional and which one(s) you'll need will depend on your application's connectivity needs. For example, the showcase sample application interacts with Twitter and Facebook, so it includes the following dependencies:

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

Note that the provider-specific modules are released separately from the main Spring Social project, so the version numbers may not align with Spring Social's version number.

Spring Social uses RestTemplate from the Spring Framework's web module when communicating with a service provider. The 3.1 version of Spring's web module will be transitively added to your project from the previous dependencies. But Spring Social will work fine with Spring 3.0.5; you'll just need to explicitly add it as a dependency:

    <dependency>
      <groupId>org.springframework</groupId>
      <artifactId>spring-web</artifactId>
      <version>3.0.5.RELEASE</version>
    </dependency>

Since Maven favors nearest dependencies over transitive dependencies, version 3.0.5 will be chosen.

When persisting connection data, Spring Social uses a TextEncryptor from Spring Security 3.1.0 to keep sensitive connection information secret. Therefore, you'll also need to add Spring Security's core module:

    <dependency>
      <groupId>org.springframework.security</groupId>
      <artifactId>spring-security-core</artifactId>
      <version>3.1.0.RC2</version>
    </dependency>

Finally, when working with OAuth 1-based service providers, Spring Social depends on the Commons Codec library to encode request signatures. If your application will be interacting with any OAuth 1-based service providers (Twitter, LinkedIn, and TripIt) you'll need Commons Codec in the project:

    <dependency>
      <groupId>commons-codec</groupId>
      <artifactId>commons-codec</artifactId>
      <version>1.5</version>
    </dependency>

TODO: Mention Commons HttpClient dependency here?

# Making connections

Obtaining authorization is the first step in establishing a connection with the provider. The authorization protocol varies across providers, but most providers are based on either OAuth 1 or OAuth 2. Although these two protocols are quite different, they both involve 3-way exchange between the service provider, the user, and the application requesting authorization. 

Spring Social's ConnectController is a Spring MVC controller that coordinates the authorization flow for OAuth 1 and OAuth 2 providers. Like any Spring MVC controller, ConnectController should be configured as a bean in the Spring application context:

    <bean id="connectController" class="org.springframework.social.connect.web.ConnectController">
      <constructor-arg value="${application.url}" />
    </bean>

The constructor argument indicates the application's base URL. This base URL will be used by ConnectController to construct callback URLs for the service provider to redirect to in the course of authorization. Here it is specified as a placeholder variable to be replaced by Spring's property placeholder support. We recommend externalizing this value as it will likely change as your application migrates from development to QA to production.

TODO: Discuss ConnectController flow here? Perhaps a diagram?

A single ConnectController can orchestrate the connection process for many different service providers. In doing so, it coordinates with a provider connection factory that it obtains from a connection factory registry. Therefore, you'll also need to configure a connection factory registry with one or more provider connection factories. For example, to support connectivity with Twitter and Facebook, the following ConnectionFactoryRegistry bean is given a TwitterConnectionFactory and a FacebookConnectionFactory:

    <bean id="connectionFactoryLocator" class="org.springframework.social.connect.support.ConnectionFactoryRegistry">
      <property name="connectionFactories">
        <list>
          <bean class="org.springframework.social.twitter.connect.TwitterConnectionFactory">
            <constructor-arg value="${twitter.consumerKey}" />
            <constructor-arg value="${twitter.consumerSecret}" />				
          </bean>
          <bean class="org.springframework.social.facebook.connect.FacebookConnectionFactory">
            <constructor-arg value="${facebook.appId}" />
            <constructor-arg value="${facebook.appSecret}" />				
          </bean>
        </list>
      </property>
    </bean>

Here, each of the connection factory beans is given a consumer key (or app ID) and a secret through constructor arguments. These are values that are assigned to an application when it is registered with a service provider. Consult the service provider's API documentation for information on how to register your application and obtain a key/secret pair.

As you can see, the values key/secret values are expressed as property placeholder variables. Again, we recommend externalizing these values as they'll likely be different across different deployment environments.

Once a connection has been created, it can be stored for long-term use. ConnectController relies on a connection repository to handle the job of persisting connections for a user. Spring Social provides a JDBC-based connection repository:

    <bean id="usersConnectionRepository" class="org.springframework.social.connect.jdbc.JdbcUsersConnectionRepository">
      <constructor-arg ref="dataSource" />
      <constructor-arg ref="connectionFactoryLocator" />
      <constructor-arg ref="textEncryptor" />
    </bean>

TODO: Discuss the expected UserConnections schema

TODO: Discuss the text encryptor dependency

TODO: Bridge into creating a user-centric connection repository

    <bean id="connectionRepository" 
          factory-bean="usersConnectionRepository" factory-method="createConnectionRepository" 
          scope="request">
      <constructor-arg value="#{request.userPrincipal}" />
    </bean>	

TODO: Describe the fact that this is request-scoped and the user principal

#. Consuming provider APIs

TODO

















