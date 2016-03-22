# Capa repositorios

## JPA Repository (Hibernate)
### Mapeo de los tipos de joda en el ORM
Se incluye en las dependencias el framework jadira
runtime 'org.jadira.usertype:usertype.core:5.0+'
Se agrega la propiedad `jadira.usertype.autoRegisterUserTypes` a true a las pasadas a Hibernate en el contexto de repositorio.
RepositoriesContext 
jpaProperties.put("jadira.usertype.autoRegisterUserTypes", "true");