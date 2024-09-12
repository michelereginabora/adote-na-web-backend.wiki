# Modelo de Domínio - Adote na Web

O Modelo de Domínio do Adote na Web representa as principais entidades do sistema e suas relações. Este modelo serve como base para entender a estrutura do negócio e guiar o desenvolvimento do software.

## Entidades Principais

1. **User (Usuário)**
   - Representa qualquer pessoa que se registra no sistema.
   - Atributos: id, nome, email, telefone, senha, tipo de perfil.

2. **ProfileType (Tipo de Perfil)**
   - Enumera os diferentes tipos de perfis de usuário.
   - Valores: ONG, INDEPENDENT_PROTECTOR, ADOPTER, COMMON_USER.

3. **NGOProfile (Perfil de ONG)**
   - Perfil específico para Organizações Não Governamentais.
   - Atributos: CNPJ, descrição, canais de comunicação, métodos de auxílio financeiro.

4. **IndependentProtectorProfile (Perfil de Protetor Independente)**
   - Perfil para protetores de animais que atuam individualmente.
   - Atributos: CPF, descrição, canais de comunicação, métodos de auxílio financeiro.

5. **AdopterProfile (Perfil de Adotante)**
   - Perfil para usuários interessados em adotar animais.
   - Atributos: preferências de adoção.

6. **CommonUserProfile (Perfil de Usuário Comum)**
   - Perfil básico para usuários sem funções específicas.
   - Atributos: informações adicionais.

7. **Location (Localização)**
   - Representa o endereço associado a perfis específicos.
   - Atributos: país, estado, cidade, endereço, número, bairro.

8. **Animal**
   - Representa um animal disponível para adoção.
   - Atributos: espécie, raça, idade, descrição, status de adoção.

9. **Adoption (Adoção)**
   - Registra o processo de adoção de um animal.
   - Atributos: data de adoção, status.

10. **Event (Evento)**
    - Representa eventos relacionados à adoção ou cuidados com animais.
    - Atributos: título, descrição, data, localização.

## Relações

- Um **User** tem um **ProfileType**.
- Um **User** está associado a um dos perfis específicos (NGO, IndependentProtector, Adopter, ou CommonUser) com base no ProfileType.
- **NGOProfile**, **IndependentProtectorProfile**, e **AdopterProfile** têm uma **Location** associada.
- Um **User** (com perfil de ONG ou Protetor Independente) pode cadastrar múltiplos **Animals**.
- Um **Animal** pode estar associado a uma **Adoption**.
- Um **User** (com perfil de Adotante) pode iniciar uma ou mais **Adoptions**.
- **NGOProfile** e **IndependentProtectorProfile** podem criar **Events**.


## Regras de Negócio Principais

1. Um usuário só pode ter um tipo de perfil ativo por vez.
2. Apenas ONGs e Protetores Independentes podem cadastrar animais para adoção.
3. Um animal só pode ser adotado por um usuário com perfil de Adotante.
4. A localização é obrigatória para ONGs, Protetores Independentes e Adotantes, mas opcional para Usuários Comuns.
5. Eventos podem ser criados apenas por ONGs e Protetores Independentes.

