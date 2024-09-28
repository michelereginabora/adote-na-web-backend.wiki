# Global Exception Handler Documentation

Centraliza o tratamento de exceções, permitindo uma gestão consistente e segura de erros em toda a aplicação.

## Componentes Principais

### Anotação da Classe

- `@ControllerAdvice`: Torna esta classe um componente especializado para tratamento de exceções globais em toda a aplicação.

### Métodos de Tratamento de Exceções

Cada método é anotado com `@ExceptionHandler` e lida com um tipo específico de exceção:

#### 1. handleInvalidCredentialsException
- Lida com: `InvalidCredentialsException`
- Retorna: Status HTTP 401 (UNAUTHORIZED)
- Resposta: Mensagem da exceção no corpo

#### 2. handleUserAlreadyExistsException
- Lida com: `UserAlreadyExistsException`
- Retorna: Status HTTP 400 (BAD_REQUEST)
- Resposta: Mensagem da exceção no corpo

#### 3. handleGenericException
- Lida com: Todas as outras exceções não tratadas especificamente
- Retorna: Status HTTP 500 (INTERNAL_SERVER_ERROR)
- Resposta: Mensagem genérica para não expor detalhes internos

### ErrorResponse

Classe personalizada que contém campos para o código de status HTTP e a mensagem de erro.

### ResponseEntity

Usado para criar respostas HTTP com corpo, status e cabeçalhos personalizados.

## Benefícios

1. **Centralização**: Todas as exceções são tratadas em um único lugar, facilitando a manutenção e consistência.
2. **Separação de Preocupações**: O código de tratamento de erros está separado da lógica de negócios.
3. **Personalização**: Permite personalizar as respostas de erro para diferentes tipos de exceções.
4. **Segurança**: O manipulador genérico evita vazar detalhes de erros internos para o cliente.