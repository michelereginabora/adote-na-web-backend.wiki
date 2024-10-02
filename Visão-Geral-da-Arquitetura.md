# Visão Geral da Arquitetura

O projeto Adote na Web utiliza a arquitetura em camadas tradicional do Spring Framework. Esta abordagem nos proporciona uma estrutura clara, modular e de fácil manutenção, aproveitando ao máximo os recursos e convenções do Spring.

## Camadas da Arquitetura

Nossa aplicação é dividida nas seguintes camadas:

1. **Camada de Apresentação (Controllers)**
2. **Camada de Serviço (Services)**
3. **Camada de Acesso a Dados (Repositories)**
4. **Camada de Modelo (Entities/DTOs)**

## Estrutura de Pacotes

```
com.adotenaweb
├── controllers
├── services
├── repositories
├── models
│   ├── entities
│   └── dtos
├── config
├── security
├── routes
└── exceptions
```

## Detalhamento das Camadas

### 1. Camada de Apresentação (Controllers)

- Responsável por receber requisições HTTP e retornar respostas.
- Utiliza anotações como `@RestController`, `@GetMapping`, `@PostMapping`, etc.
- Realiza validação básica de entrada e chama os serviços apropriados.

### 2. Camada de Serviço (Services)

- Contém a lógica de negócios da aplicação.
- Orquestra chamadas entre diferentes componentes e repositórios.
- Utiliza a anotação `@Service` do Spring.

### 3. Camada de Acesso a Dados (Repositories)

- Interage diretamente com o banco de dados.
- Utiliza Spring Data JPA com interfaces que estendem `JpaRepository`.
- Pode conter consultas personalizadas usando `@Query`.

### 4. Camada de Modelo (Entities/DTOs)

- **Entities**: Representam as tabelas do banco de dados.
- **DTOs (Data Transfer Objects)**: Usados para transferir dados entre camadas.

### 5. Rotas (Routes) e Segurança (JWT)
- As rotas estão organizadas em diferentes categorias para facilitar o gerenciamento de acessos:
  - **Rotas Públicas**: Acessíveis sem autenticação.
  - **Rotas Admin**: Exclusivas para usuários com privilégios de administrador.
  - **Rotas Autenticadas**: Requerem autenticação via JWT para acesso.

- Na pasta `Security`, a segurança da aplicação é configurada usando JWT (JSON Web Tokens), com os seguintes componentes principais:
  - **`JwtFilter`**: Filtro responsável por interceptar requisições e validar o token JWT presente nos cabeçalhos.
  - **`TokenService`**: Serviço responsável pela geração, validação e manipulação dos tokens JWT.
  - **`SecurityConfig`**: Classe de configuração de segurança que define as regras de acesso às rotas, aplicando autenticação e autorização.

## Boas Práticas do Spring

1. **Injeção de Dependência**: Utilizamos `@Autowired` ou injeção via construtor.
2. **Configuração**: Usamos classes com `@Configuration` para setup de beans.
3. **Profiles**: Implementamos perfis para diferentes ambientes (dev, test, prod).
4. **Exception Handling**: Utilizamos `@ControllerAdvice` para tratamento centralizado de exceções.
5. **Validation**: Empregamos Bean Validation (`@Valid`) para validação de dados de entrada.

## Fluxo de Dados

1. As requisições HTTP são recebidas pelos Controllers.
2. Os Controllers validam os dados de entrada e chamam os Services apropriados.
3. Os Services implementam a lógica de negócios e interagem com os Repositories conforme necessário.
4. Os Repositories executam operações no banco de dados.
5. Os dados fluem de volta através das camadas, geralmente convertidos em DTOs antes de serem retornados ao cliente.

## Segurança

- Implementamos autenticação e autorização usando Spring Security.
- Utilizamos JWT (JSON Web Tokens) para gerenciar sessões de usuário.
- Configuramos CORS e CSRF protection.

## Testes

a ser definido

## Considerações Adicionais

- Utilizamos Lombok para reduzir boilerplate code.
- Swagger/OpenAPI para documentação automática da API.
- Implementamos logging consistente em toda a aplicação.

Esta arquitetura nos permite desenvolver de forma rápida e eficiente, aproveitando ao máximo os recursos do Spring Framework, mantendo uma separação clara de responsabilidades e facilitando a manutenção e escalabilidade do sistema.