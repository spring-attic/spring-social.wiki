The following steps will get you up and running with Spring Social in your web application. It assumes that you're familiar with Spring and Spring MVC and will be adding Spring Social to an existing Spring MVC application.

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

    <bean id="connectController" class="org.springframework.social.connect.web.ConnectController">
      <constructor-arg value="${application.url}" />
    </bean>

### Connection Factory Registry and Provider Connection Factories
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

### Connection Repository

    <bean id="usersConnectionRepository" class="org.springframework.social.connect.jdbc.JdbcUsersConnectionRepository">
      <constructor-arg ref="dataSource" />
      <constructor-arg ref="connectionFactoryLocator" />
      <constructor-arg ref="textEncryptor" />
    </bean>
    
    <bean id="connectionRepository" 
          factory-bean="usersConnectionRepository" factory-method="createConnectionRepository" 
          scope="request">
      <constructor-arg value="#{request.userPrincipal}" />
    </bean>	

## 3. Create Provider Connection Views 

TODO (e.g., connect/twitterConnect.jsp and connect/twitterConnected.jsp)

## 4. Consume Provider APIs

TODO

## 5. Enjoy using Spring Social!

Refer to the [reference documentation](http://static.springsource.org/spring-social/docs/1.0.x/reference/html/index.html) for more details on using Spring Social.
















