# Spring-Boot-Project

## Name : Gajalakshmi V

## Register Number : 212223040047

## Project Overview

This project demonstrates the basic implementation of Spring Security in a Spring Boot application. It covers
default authentication, login functionality, endpoint protection, and basic security configuration.
The main objective is to understand how Spring Security protects web applications from unauthorized access.

## Technologies Used

Java 17

Spring Boot 4.2.0

Spring Security

Spring Web

Maven

IntelliJ IDEA


## Project Structure

```

SpringSecurityDemo/
│
├── src/
│   └── main/
│       ├── java/
│       │   └── com/example/springsecuritydemo/
│       │       ├── SpringSecurityDemoApplication.java
│       │       ├── HomeController.java
│       │       └── SecurityConfig.java
│       │
│       └── resources/
│           └── application.properties
│
├── pom.xml
└── README.md

```

## Dependencies

The following dependencies are used:

Spring Boot Starter Web

Spring Boot Starter Security

Spring Security provides authentication and authorization features to protect application endpoints.

## Features

1.Spring Security integration with Spring Boot.

2.Default login page provided by Spring Security.

3.Username and password-based authentication.

4.Protection of application endpoints.

5.Public endpoint access using permitAll().

6.Restricted endpoint access using authenticated().

## Security Configuration

The SecurityConfig.java class configures application security using SecurityFilterChain.

```
@Configuration
public class SecurityConfig {

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http)
            throws Exception {

        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/public").permitAll()
                .anyRequest().authenticated()
            )
            .formLogin(form -> form.permitAll());

        return http.build();
    }
}

````

## Security Rules

Method	         Description
permitAll()	     Allows access without authentication
authenticated()	 Requires user authentication
formLogin()	     Enables the default login form

## API Endpoints

HTTP Method	       Endpoint	    Access
GET                  	/	        Authenticated users
GET                  	/public	  All users

## Default Login Credentials

Field	     Value
Username	 user
Password	 Generated password from console

## How to Run the Project

1.Clone or download this repository.

2.Open the project in IntelliJ IDEA.

3.Make sure Java 17 or the required compatible JDK is installed.

4.Open the pom.xml file and load Maven dependencies.

5.Run SpringSecurityDemoApplication.java.

6.Open your browser and visit:
http://localhost:8080/

7.Enter the username and generated password from the console.

8.After successful login, access the protected endpoint.


## Testing

Access / without logging in to verify authentication protection.

Access /public to verify public endpoint access.

Log in using the generated credentials.

Access / again after successful authentication.


## Learning Outcomes

Understanding Spring Security fundamentals.

Learning authentication and authorization.

Configuring HTTP security using SecurityFilterChain.

Understanding public and protected endpoints.

Integrating Spring Security into a Spring Boot project.

## Future Enhancements

Custom login and registration pages.

Database-based authentication using MySQL.

Password encryption using BCrypt.

UserDetailsService implementation.

Role-based authorization.

JWT authentication.


## Output

<img width="797" height="450" alt="image" src="https://github.com/user-attachments/assets/cc0ed689-9513-42cc-8b70-c00e2b2c894d" />

<img width="798" height="445" alt="image" src="https://github.com/user-attachments/assets/ca4b1220-7270-4984-bcc7-492b30cfedb8" />
