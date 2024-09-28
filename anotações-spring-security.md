# Spring Security: Anotações e Configurações

## Menu

1. [Anotações](#anotações)
   - [@EnableWebSecurity](#enablewebsecurity)
2. [Interfaces](#interfaces)
   - [PasswordEncoder](#passwordencoder)
3. [Configurações de Segurança](#configurações-de-segurança)
   - [SecurityFilterChain](#securityfilterchain)
4. [Considerações para Produção](#considerações-para-produção)

---

## Anotações

### @EnableWebSecurity

Habilita o suporte à segurança web do Spring Security.

## Interfaces

### PasswordEncoder

Interface do Spring Security usada para codificar senhas de forma segura.

## Configurações de Segurança

### SecurityFilterChain

Configura a cadeia de filtros de segurança HTTP. Principais configurações:

1. **CSRF Desabilitado**: Comum em APIs RESTful stateless.
2. **Gerenciamento de Sessão Stateless**: Não mantém estado de sessão.
3. **Autorização de Requisições**: Configura permissões de acesso.

## A implementar:

1. **Autenticação JWT**: Para gerenciar tokens de acesso em API stateless.
2. **Proteção de Rotas Específicas**: Restringir acesso a endpoints sensíveis.
3. **Configuração de Cors**: Controle de acesso de origens cruzadas.
4. **Logging e Monitoramento**: Rastreamento de tentativas de acesso e ameaças.