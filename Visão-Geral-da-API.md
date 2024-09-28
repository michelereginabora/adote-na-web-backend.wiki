# Visão Geral da API - Adote na Web

## Características Gerais
- RESTful
- Stateless
- Usa JSON para serialização de dados
- Autenticação via JWT (JSON Web Tokens)
- Versionamento: v1

## Base URL
_(a implementar)_

## Endpoints

### Autenticação
- POST `/auth/login`
  - Autentica o usuário e retorna um token JWT
- POST `/auth/register`
  - Registra um novo usuário

### Usuários
_(a implementar)_


### Animais
_(a implementar)_


### Adoções
_(a implementar)_


### Outros ...


## Padrões de Resposta

### Sucesso
```json
{
  "status": "success",
  "data": { ... }
}
```

### Erro
```json
{
  "status": "error",
  "message": "Descrição do erro"
}
```

## Paginação
- Usada em endpoints que retornam múltiplos itens
- Parâmetros: `page` (default: 1) e `size` (default: 20)
- Exemplo: GET `/animals?page=2&size=15`

## Filtros
- Implementados via query parameters
- Exemplo: GET `/animals?species=dog&age=young`

## Ordenação
- Parâmetro: `sort`
- Exemplo: GET `/animals?sort=age,desc`

## Autenticação
- Todas as requisições (exceto login e registro) devem incluir o header:
  `Authorization: Bearer {jwt_token}`

## Rate Limiting
_(a implementar)_
