# Instalando o Docker

Siga os passos oficiais no link abaixo para ainstalação do Docker contendo o plugin compose para seu sistema

[Docker Compose](https://docs.docker.com/compose/install/)

***

# Configurar para utilização sem superusuário (linux)

1. Crie o grupo docker caso o mesmo não exista
```sudo groupadd docker```
2. Adicione seu usuário no grupo
```sudo usermod -aG docker $USER```
3. faça logout e login ou reinicie o sistema

***

# Execução da aplicação
1. Clone o repositório
```https://github.com/vinicius-10/CertificadoraCompetencia3```
2. Abra uma um terminal na pasta do repositório
3. Execute ```docker compose up --build```
