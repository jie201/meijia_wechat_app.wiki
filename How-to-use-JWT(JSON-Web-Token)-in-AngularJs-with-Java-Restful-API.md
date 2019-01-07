Environment: AngularJs 1.7, Springboot 2.0> 
Dependency: 
In frontend side, angularjs-jwt v0.1.10 is required.
npm install angularjs
In Backend side, jsonwebtoken is required. Please include this dependency into pom.xml in Java project.
<dependency>
 <groupId>io.jsonwebtoken</groupId>
 <artifactId>jjwt</artifactId>
 <version>0.6.0</version>
</dependency> 

Steps:
In Backend side:
1. Generate Token in backend side and specify their expire time separately.
2. Create RefreshToken API to refresh AccessToken when AccessToken expires while RefreshToken is valid.
3. Create Login API to verify username and password to authenticate the user. Call the Token Generation and return the tokens to client via response data.
4. Add Interceptors in ServletConext Config to excludes some API paths.
5. Create an interceptor to handle pre HTTP request, such as token verification.

In Frontend side:
1. Add two interceptors, a jwtInterceptor to tackle jwt token issue, such as adding token to HTTP request header, refreshing AccessToken when it expires, etc. and httpInterceptor to handle generic HTTP requests, for example, unified error handling.
2. Add Login post method to authenticate user and get tokens.
3. Store all the tokens in localstorage.
4. Send new request to backend.
 4.1 If AccessToken is valid, send the http with accesstoken in header to backend.
 4.2 If AccessToken expires and RefreshToken is valid, call RefreshToken API to generate a new AccessToken and prolong the lease period.
 4.3 If RefreshToken expires, http interceptor will intercept it and locate it to Login page.
