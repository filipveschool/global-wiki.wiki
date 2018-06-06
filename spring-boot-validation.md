## validation
* [x] http://www.baeldung.com/spring-mvc-custom-validator
* [ ] https://g00glen00b.be/validating-the-input-of-your-rest-api-with-spring/
* [ ] https://g00glen00b.be/handling-errors-with-spring-mvc/
* [ ] https://g00glen00b.be/spring-form-validation/
* [ ] http://www.baeldung.com/registration-password-strength-and-rules
* [ ] http://www.baeldung.com/spring-dynamic-dto-validation
* [ ] http://www.baeldung.com/global-error-handler-in-a-spring-rest-api
* [ ] http://www.baeldung.com/exception-handling-for-rest-with-spring
* [ ] http://www.baeldung.com/spring-exceptions
* [ ] http://www.baeldung.com/javax-validation
* [ ] https://blog.codecentric.de/en/2017/11/dynamic-validation-spring-boot-validation/
* [ ] http://www.springboottutorial.com/spring-boot-validation-for-rest-services
* [ ] http://www.baeldung.com/spring-data-rest-validators
* [ ] https://howtodoinjava.com/spring/spring-boot2/spring-rest-request-validation/
* [ ] https://dzone.com/articles/implementing-validation-for-restful-services-with
* [ ] http://www.bbenson.co/post/spring-validations-with-examples/
* [ ] https://mydevgeek.com/spring-boot-rest-web-service-part-3-exception-handling-validation-using-controlleradvice-valid-custom-annotations/
* [ ] https://javapointers.com/tutorial/custom-validator-in-spring-mvc/
* [ ] https://www.journaldev.com/2668/spring-validation-example-mvc-validator
* [ ] http://dolszewski.com/spring/custom-validation-annotation-in-spring/
* [ ] http://www.baeldung.com/spring-mvc-custom-validator
* [ ] http://javasampleapproach.com/spring-framework/create-custom-validation-spring
* [ ] https://medium.com/@crb3/spring-boot-conditional-validation-example-2dd23af22539
* [ ] https://lmonkiewicz.com/programming/get-noticed-2017/spring-boot-rest-request-validation/
* [ ] https://www.javadevjournal.com/spring-mvc/spring-mvc-custom-validator/
* [ ] http://www.springboottutorial.com/spring-boot-validation-for-rest-services
* [ ] http://therealdanvega.com/blog/2017/05/01/add-validation-spring-entities
* [ ] http://therealdanvega.com/blog/2017/05/01/add-validation-spring-entities
* [ ] https://lmonkiewicz.com/programming/get-noticed-2017/spring-boot-rest-request-validation/
* [ ] http://dolszewski.com/spring/custom-validation-annotation-in-spring/
* [ ] https://medium.com/@ladislavGazo/jsr-303-validation-modularity-in-spring-boot-multi-module-project-ee22c2569c34
* [ ] https://www.javaquery.com/2018/02/constraints-validation-for-user-inputs.html
* [ ] http://www.baeldung.com/javax-validation-method-constraints
* [ ] http://javasampleapproach.com/spring-framework/create-custom-validation-spring
* [ ] https://www.javadevjournal.com/spring-mvc/spring-mvc-custom-validator/

* [ ] https://www.javaquery.com/2018/02/passing-and-validating-requestparam-in.html

## important

* [ ] https://docs.jboss.org/hibernate/stable/validator/reference/en-US/html_single/#section-message-interpolation
* [ ] https://github.com/spring-projects/spring-boot/issues/9652
``
Resolve any message parameters by using them as key for the resource bundle ValidationMessages. If this bundle contains an entry for a given message parameter, that parameter will be replaced in the message with the corresponding value from the bundle. This step will be executed recursively in case the replaced value again contains message parameters. The resource bundle is expected to be provided by the application developer, e.g. by adding a file named ValidationMessages.properties to the classpath. You can also create localized error messages by providing locale specific variations of this bundle, such as ValidationMessages_en_US.properties. By default, the JVM’s default locale (Locale#getDefault()) will be used when looking up messages in the bundle.
``
``
Resolve any message parameters by using them as key for a resource bundle containing the standard error messages for the built-in constraints as defined in Appendix B of the Bean Validation specification. In the case of Hibernate Validator, this bundle is named org.hibernate.validator.ValidationMessages. If this step triggers a replacement, step 1 is executed again, otherwise step 3 is applied.
``
``
Resolve any message parameters by replacing them with the value of the constraint annotation member of the same name. This allows to refer to attribute values of the constraint (e.g. Size#min()) in the error message (e.g. "must be at least ${min}").
``