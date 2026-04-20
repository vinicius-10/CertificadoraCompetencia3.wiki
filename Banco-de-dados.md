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

## 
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
