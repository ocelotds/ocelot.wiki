## Scope managements
####For Spring, all scopes are managed by Spring types
There are 4 main types of Scope with Spring :  
- singleton
- prototype
- request
- session
- global-session

Ocelot manage 2 types of scope :  
- Scope.MANAGED (default)
- Scope.SESSION

Ocelot Scope doesn't impact effective scope for Spring Bean, scope of Bean is used.

Results :  
- singleton + MANAGED = APPLICATION Scope
- singleton + SESSION = APPLICATION Scope
- prototype + MANAGED = REQUEST Scope
- prototype + SESSION = REQUEST Scope
- request + MANAGED = REQUEST Scope
- request + SESSION = REQUEST Scope
- session + MANAGED = SESSION Scope
- session + SESSION = SESSION Scope
- global-session + MANAGED = SESSION Scope
- global-session + SESSION = SESSION Scope
