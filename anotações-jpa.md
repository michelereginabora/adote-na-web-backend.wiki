# Anotações e Interfaces JPA em Uso

## Menu

1. [Interfaces de Repositório](#interfaces-de-repositório)
   - [JpaRepository](#jparepository)
   - [CrudRepository](#crudrepository)
   - [PagingAndSortingRepository](#pagingandsortingrepository)
2. [Métodos de Consulta Derivados](#métodos-de-consulta-derivados)
3. [Anotações JPA](#anotações-jpa)
   - [@Entity](#entity)

---

## Interfaces de Repositório

### JpaRepository

`JpaRepository` é uma interface do Spring Data JPA que combina funcionalidades de `CrudRepository` e `PagingAndSortingRepository`, além de adicionar métodos específicos do JPA.

Exemplo de uso:
```java
public interface UserRepository extends JpaRepository<User, Long> {
    // Métodos personalizados podem ser adicionados aqui
}
```

Características:
- Herda métodos CRUD básicos
- Suporta paginação e ordenação
- Inclui métodos específicos do JPA, como `flush()` e `saveAndFlush()`

### CrudRepository

Interface que fornece operações CRUD genéricas.

Métodos principais:
- `save()`: Salva uma entidade
- `findById()`: Busca uma entidade por ID
- `findAll()`: Retorna todas as entidades
- `delete()`: Remove uma entidade
- `count()`: Retorna o número de entidades

### PagingAndSortingRepository

Estende `CrudRepository` e adiciona métodos para paginação e ordenação.

Métodos adicionais:
- `findAll(Sort sort)`: Retorna todas as entidades ordenadas
- `findAll(Pageable pageable)`: Retorna uma página de entidades

## Métodos de Consulta Derivados

O Spring Data JPA permite criar consultas automaticamente baseadas no nome dos métodos.

Exemplos:
```java
User findByEmail(String email);
User findByPhone(String phone);
```

Estes métodos são automaticamente implementados pelo Spring Data JPA com base nos nomes dos campos da entidade.

## Anotações JPA

### @Entity

Marca uma classe como uma entidade JPA, indicando que ela representa uma tabela no banco de dados.

Exemplo:
```java
@Entity
public class User {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    private String username;
    private String email;
    // outros campos e métodos...
}
```

