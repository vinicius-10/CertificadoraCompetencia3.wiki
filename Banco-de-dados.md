<!-- 

|o	o|	0/1
||	||	1/1
}o	o{	0/n
}|	|{	1/n

-->

## Modelo entidade relacionamento
```mermaid
erDiagram
    USERS ||--|| ADDRESS : "have"
    USERS ||--o{ STATUS_HISTORY : "change"
    USERS ||--o{ ACCESS_LOGS : "register"
    USERS ||--o{ PASSWORD_RECOVERY_TOKENS : "request"
    USERS ||--o{ USER_BLOCKS : "undergo"

    USERS {
        uuid id PK
        enum type_user
	string code_institutional UK
	string password
	string name
	string email UK
	string cpf
	string rg
	enum nationality
	string marital
	string profession
	enum profile
	enum status
	timestamp created_at
	timestamp update_at
    }

    ADDRESS {
        uuid  id PK
        uuid user_id FK
        string postal_code
        string street
        string number
        string complement
        string neighborhood
        string city
        string state
        string country
    }

    STATUS_HISTORY{
        uuid id PK
        uuid user_id FK
        enum previous_status
        enum new_status
        timestamp created_at
        uuid changed_by_user_id FK
    }

    ACCESS_LOGS{
        uuid id PK
        uuid user_id FK
        string attempted__user
        timestamp accessed_at
        boolean is_successful
    }

    PASSWORD_RECOVERY_TOKENS {
        uuid id PK
        uuid user_id FK
        string token UK
        boolean is_used
        timestamp created_at
        timestamp expires_at
    }

    USER_BLOCKS {
        uuid id PK
        uuid user_id FK
        timestamp blocked_at 
        timestamp desbloqueio_em
        
    }
```


## 📕 Dicionário de Dados

## Tabela: USERS
Armazena os dados principais, credenciais e perfil de acesso.
| Coluna | Tipo | PK/FK? | Obrigatório? | Descrição |
| :--- | :--- | :---: | :---: | :--- |
|id| UUID | PK | Sim | Identificador único universal.                      |
|code_institutional| VARCHAR(20) | UK | Sim | Registro Acadêmico (Login). Deve ser único.  |
|password| VARCHAR(255) | - | Sim | Senha criptografada com Bcrypt.      |
|name| VARCHAR(150) | - | Sim | Nome completo da voluntária/admin.|
|email | VARCHAR(100) | UK | Sim | E-mail para contato e recuperação. Único.|
|cpf | VARCHAR(255) | UK | Sim | CPF (Criptografado em repouso).            |
|rg | VARCHAR(255) | UK  | Sim | RG (Criptografado em repouso).               |
|nationality| VARCHAR(50) | - | Sim | País de origem.                    |
|enum| VARCHAR(30) | - | Não |'Solteiro(a)','Casado(a)', 'Divorciado(a)', 'Viúvo(a)', 'União Estável'          |
|profession | VARCHAR(100) | - | Não | Profissão ou área de atuação.     |
|profile | ENUM | - | Sim | 'Coordenadora', 'Admin' ou 'Voluntaria'.         |
|status | ENUM | - | Sim | 'Ativa', 'Desligada' ou 'Excluída'.              |
|created_at| TIMESTAMP | - | Sim | Data e hora do cadastro inicial.      |
|update_at| TIMESTAMP | - | Sim | Última modificação no registro.   |


## Tabela: ADDRESS
Armazena a localização das voluntárias (Relacionamento 1:1).
| Coluna | Tipo | PK/FK? | Obrigatório? | Descrição |
| :--- | :--- | :---: | :---: | :--- |
|id|uuid|PK|Sim|  Identificador único universal.               |
|user_id|UUID|FK|Sim|Referência ao ID da tabela usuarios.|
|postal_code|VARCHAR(8)|-|Sim|Código de Endereçamento Postal.       |
|street|VARCHAR(150)|-|Sim|"Nome da rua| avenida| etc." |
|number|VARCHAR(20)|-|Sim|Número da residência ou 'S/N'.    |
|complement|VARCHAR(100)|-|Não|"Apto| Bloco| Casa 2| etc." |
|neighborhood|VARCHAR(100)|-|Sim|Bairro ou distrito.              |
|city|VARCHAR(100)|-|Sim|Cidade de residência.            |
|state|VARCHAR(100)|-|Sim|"Sigla do estado (Ex: SP| PR)."       |
|country|VARCHAR(50)|-|Sim|País (Default: 'Brasil').           |

## Tabela: STATUS_HISTORY
Logs para auditoria e relatórios do projeto.
| Coluna | Tipo | PK/FK? | Obrigatório? | Descrição |
| :--- | :--- | :---: | :---: | :--- |
|id|UUID|PK|Sim|Identificador único universal.                                 |
|user_id|UUID|FK|Sim|Usuário que sofreu a alteração.              |
|changed_by_user_id|UUID|FK|Sim|Referência ao ID do usuário que alterou.|
|previous_status|ENUM|-|Sim|Status antes da mudança.                 |
|new_status|ENUM|-|Sim|Status após a mudança.                       |
|created_at|TIMESTAMP|-|Sim|Momento exato da mudança.            |

## tabela: ACCESS_LOGS
Para controle de segurança e auditoria (Módulo Autenticação).
| Coluna | Tipo | PK/FK? | Obrigatório? | Descrição |
| :--- | :--- | :---: | :---: | :--- |
|id|UUID|PK|Sim|Identificador único universal.                                 |
|user_id|UUID|FK|Não|Usuário que tentou realizar login.              |
|attempted__user|VARCHAR(255)|-| Sim | CPF que foi utilizado para login |
|accessed_at|TIMESTAMP|-|Sim|Momento exato que tentou logar.            |
|is_successful|BOOLEAN|-|Sim|Autenticação foi aprovada com sucesso   |


## Tabela: PASSWORD_RECOVERY_TOKENS
Gerenciamento de links de redefinição de senha.
| Coluna | Tipo | PK/FK? | Obrigatório? | Descrição |
| :--- | :--- | :---: | :---: | :--- |
|id|UUID|PK|Sim|Identificador único universal.                  |
|user_id|UUID|FK|Sim|Usuário que solicitou a troca.         |
|token|VARCHAR(255)|UK|Sim|Hash único enviado por e-mail.      |
|is_used|BOOLEAN|-|Sim|Garante que o token seja usado uma vez.   |
|created_at|TIMESTAMP|-|Sim|Momento da geração do token.     |
|expires_at|TIMESTAMP|-|Sim|Data limite.                   |


## Tabela: USER_BLOCKS
Controle de bloqueio temporário por força bruta.
| Coluna | Tipo | PK/FK? | Obrigatório? | Descrição |
| :--- | :--- | :---: | :---: | :--- |
|id|INT|PK|Sim|Identificador único universal.                                |
|user_id|UUID|FK|Sim|Usuário que foi bloqueado.                      |
|blocked_at|TIMESTAMP|-|Sim|Início do período de bloqueio.           |
|desbloqueio_em|TIMESTAMP|-|Sim|Fim do bloqueio.                        |
