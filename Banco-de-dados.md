<!-- 

|o	o|	0/1
||	||	1/1
}o	o{	0/n
}|	|{	1/n

-->

## Modelo entidade relacionamento
```mermaid
erDiagram
    USUARIOS ||--|| ENDERECOS : "possui"
    USUARIOS ||--o{ HISTORICO_STATUS : "altera"
    USUARIOS ||--o{ LOGS_ACESSO : "registra"
    USUARIOS ||--o{ RECOVERY_TOKENS : "solicita"
    USUARIOS ||--o{ USER_BLOCKS : "sofre"

    USUARIOS {
        uuid id PK
        string ra UK
        string senha_hash
        string nome_completo
        string email UK
        string cpf
        string rg
        string nacionalidade
        string estado_civil
        string profissao
        enum perfil
        enum status
        timestamp data_criacao
        timestamp data_atualizacao
    }

    ENDERECOS {
        int id PK
        uuid usuario_id FK
        string cep
        string logradouro
        string numero
        string complemento
        string bairro
        string cidade
        char estado
        string pais
    }

    HISTORICO_STATUS {
        int id PK
        uuid usuario_id FK
        enum status_anterior
        enum status_novo
        timestamp data_alteracao
        uuid alterado_por_id FK
    }

    LOGS_ACESSO {
        int id PK
        uuid usuario_id FK
        timestamp data_acesso
        boolean sucesso
    }

    RECOVERY_TOKENS {
        int id PK
        string token UK
        uuid usuario_id FK
        timestamp data_criacao
        timestamp data_expiracao
        boolean usado
    }

    USER_BLOCKS {
        int id PK
        uuid usuario_id FK
        timestamp data_bloqueio
        timestamp desbloqueio_em
    }
```


## 📕 Dicionário de Dados

## Tabela: usuarios
Armazena os dados principais, credenciais e perfil de acesso.
| Coluna | Tipo | PK/FK? | Obrigatório? | Descrição |
| :--- | :--- | :---: | :---: | :--- |
|id | UUID | PK | Sim | Identificador único universal.                      |
|ra | VARCHAR(20) | UK | Sim | Registro Acadêmico (Login). Deve ser único.  |
|senha_hash | VARCHAR(255) | - | Sim | Senha criptografada com Bcrypt.      |
|nome_completo | VARCHAR(150) | - | Sim | Nome completo da voluntária/admin.|
|email | VARCHAR(100) | UK | Sim | E-mail para contato e recuperação. Único.|
|cpf | VARCHAR(255) | UK | Sim | CPF (Criptografado em repouso).            |
|rg | VARCHAR(255) | - | Sim | RG (Criptografado em repouso).               |
|nacionalidade | VARCHAR(50) | - | Sim | País de origem.                    |
|estado_civil | VARCHAR(30) | - | Não | Estado civil da voluntária.         |
|profiss	ao | VARCHAR(100) | - | Não | Profissão ou área de atuação.     |
|perfil | ENUM | - | Sim | 'Coordenadora', 'Admin' ou 'Voluntaria'.         |
|status | ENUM | - | Sim | 'Ativa', 'Desligada' ou 'Excluída'.              |
|data_criacao | TIMESTAMP | - | Sim | Data e hora do cadastro inicial.      |
|data_atualizacao | TIMESTAMP | - | Sim | Última modificação no registro.   |

## Tabela: enderecos
Armazena a localização das voluntárias (Relacionamento 1:1).
| Coluna | Tipo | PK/FK? | Obrigatório? | Descrição |
| :--- | :--- | :---: | :---: | :--- |
|id|INT|PK|Sim|ID auto-incremento.                          |
|usuario_id|UUID|FK|Sim|Referência ao ID da tabela usuarios.|
|cep|VARCHAR(8)|-|Sim|Código de Endereçamento Postal.       |
|logradouro|VARCHAR(150)|-|Sim|"Nome da rua| avenida| etc." |
|numero|VARCHAR(20)|-|Sim|Número da residência ou 'S/N'.    |
|complemento|VARCHAR(100)|-|Não|"Apto| Bloco| Casa 2| etc." |
|bairro|VARCHAR(100)|-|Sim|Bairro ou distrito.              |
|cidade|VARCHAR(100)|-|Sim|Cidade de residência.            |
|estado|CHAR(2)|-|Sim|"Sigla do estado (Ex: SP| PR)."       |
|pais|VARCHAR(50)|-|Sim|País (Default: 'Brasil').           |

## Tabela: historico_status
Logs de auditoria para mudanças de situação no projeto.
| Coluna | Tipo | PK/FK? | Obrigatório? | Descrição |
| :--- | :--- | :---: | :---: | :--- |
|id|INT|PK|Sim|ID auto-incremento.                                   |
|usuario_id|UUID|FK|Sim|Usuário que sofreu a alteração.              |
|status_anterior|ENUM|-|Sim|Status antes da mudança.                 |
|status_novo|ENUM|-|Sim|Status após a mudança.                       |
|data_alteracao|TIMESTAMP|-|Sim|Momento exato da mudança.            |
|alterado_por_id|UUID|FK|Sim|Referência ao ID do usuário que alterou.|


## Tabela: recovery_tokens
Gerenciamento de links de redefinição de senha.
| Coluna | Tipo | PK/FK? | Obrigatório? | Descrição |
| :--- | :--- | :---: | :---: | :--- |
|id|INT|PK|Sim|ID auto-incremento.                             |
|usuario_id|UUID|FK|Sim|Usuário que tentou o acesso.           |
|data_acesso|TIMESTAMP|-|Sim|Data e hora da tentativa.         |
|sucesso|BOOLEAN|-|Sim|"true para sucesso| false para erro."   |

## Tabela: historico_status
Logs de auditoria para mudanças de situação no projeto.
| Coluna | Tipo | PK/FK? | Obrigatório? | Descrição |
| :--- | :--- | :---: | :---: | :--- |
|id|INT|PK|Sim|ID auto-incremento.                             |
|token|VARCHAR(255)|UK|Sim|Hash único enviado por e-mail.      |
|usuario_id|UUID|FK|Sim|Usuário que solicitou a troca.         |
|data_criacao|TIMESTAMP|-|Sim|Momento da geração do token.     |
|data_expiracao|TIMESTAMP|-|Sim|Data limite.                   |
|usado|BOOLEAN|-|Sim|Garante que o token seja usado uma vez.   |

## Tabela: user_blocks
Controle de bloqueio temporário por força bruta.
| Coluna | Tipo | PK/FK? | Obrigatório? | Descrição |
| :--- | :--- | :---: | :---: | :--- |
|id|INT|PK|Sim|ID auto-incremento.                                      |
|usuario_id|UUID|FK|Sim|Usuário que foi bloqueado.                      |
|data_bloqueio|TIMESTAMP|-|Sim|Início do período de bloqueio.           |
|desbloqueio_em|TIMESTAMP|-|Sim|Fim do bloqueio.                        |
