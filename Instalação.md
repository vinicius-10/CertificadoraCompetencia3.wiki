# Guia de Instalação no Linux e Execução
link do vídeo com guia para instalação
- [Link youtube tutorial de instalação](https://www.youtube.com/watch?v=evStuCSj7BQ)
## Pré-requisitos

Instale o Docker (ver.29.4) com o plugin Compose seguindo a documentação oficial para o seu sistema operacional:

- [Instalar Docker + Compose](https://docs.docker.com/compose/install/)

---

## Configuração no Linux — executar sem superusuário

Por padrão, o Docker requer `sudo`. Para usar sem ele, adicione seu usuário ao grupo `docker`:

```bash
# 1. Crie o grupo docker (se ainda não existir)
sudo groupadd docker

# 2. Adicione seu usuário ao grupo
sudo usermod -aG docker $USER
```

> **Atenção:** faça logout e login novamente (ou reinicie o sistema) para as alterações terem efeito.

---

## Executando a aplicação

**1. Clone o repositório**
```bash
git clone https://github.com/vinicius-10/CertificadoraCompetencia3
```

**2. Acesse a pasta do projeto**
```bash
cd CertificadoraCompetencia3
```

**3. Preencha o env.example**

Edite o arquivo, ajuste as configurações conforme necessário e renomeie-o para .env usando o comando:

```bash
mv env.example .env
```

**4. Suba os containers**
```bash
docker compose up --build
```

A aplicação estará disponível em `http://localhost:5000`.