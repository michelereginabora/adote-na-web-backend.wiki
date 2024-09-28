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
[Clique aqui](https://github.com/michelereginabora/adote-na-web-backend/wiki/Endpoints)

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
