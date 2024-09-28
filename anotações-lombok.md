# Anotações Lombok em Uso

## Menu

1. [@Data](#data)
   - [Uso em Entidades](#uso-em-entidades)
   - [Uso em DTOs](#uso-em-dtos)
2. [Comparação: DTOs vs Entidades](#comparação-dtos-vs-entidades)

---

## Detalhes das Anotações

### @Data

A anotação @Data do Lombok é uma anotação composta que gera automaticamente vários métodos comuns:

- Getters para todos os campos
- Setters para todos os campos não-final
- Um método `toString()`
- Um método `equals()`
- Um método `hashCode()`
- Um construtor sem argumentos

#### Uso em Entidades

Em entidades JPA, @Data é usado para reduzir código boilerplate, tornando a classe mais limpa e fácil de manter.

Exemplo:
```java
@Entity
@Data
public class User {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    private String username;
    private String email;
    // outros campos...
}
```

#### Uso em DTOs

Em DTOs (Data Transfer Objects), @Data é utilizado de maneira similar às entidades, gerando automaticamente getters, setters, `equals()`, `hashCode()` e `toString()`.

Exemplo:
```java
@Data
public class UserRegistrationDTO {
    private String username;
    private String email;
    private String password;
    // outros campos relevantes para o registro...
}
```

## Comparação: DTOs vs Entidades

1. **Propósito**:
   - DTOs: Usados para transferir dados entre camadas da aplicação, especialmente entre o cliente e o servidor.
   - Entidades: Representações diretas de tabelas no banco de dados.

2. **Anotações**:
   - DTOs: Geralmente não possuem anotações JPA.
   - Entidades: Incluem anotações JPA como @Entity, @Table, @Id, etc.

3. **Uso Específico**:
   - DTOs (ex: UserRegistrationDTO): Específicos para processos como registro de usuário.
   - Entidades: Representam a estrutura de dados persistente.

4. **Segurança**:
   - DTOs: Ajudam a controlar quais dados são expostos e aceitos durante processos específicos.
   - Entidades: Representam todos os dados do objeto, potencialmente incluindo informações sensíveis.

5. **Flexibilidade**:
   - DTOs: Podem ser facilmente modificados sem afetar a estrutura do banco de dados.
   - Entidades: Mudanças geralmente implicam em alterações no esquema do banco de dados.

6. **Validação**:
   - DTOs: Frequentemente usados para validar dados de entrada antes de criar ou atualizar entidades.
   - Entidades: Geralmente contêm validações relacionadas à integridade dos dados persistidos.


