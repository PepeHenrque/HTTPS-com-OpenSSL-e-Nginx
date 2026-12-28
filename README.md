# Laboratório Prático: HTTPS com OpenSSL e Nginx

**Aponti Academy | Trilha de DevOps**
**Componente:** Segurança / Infraestrutura / DevOps
**Ambiente previsto:** Windows 10/11 + PowerShell + Docker Desktop

Este projeto implementa um servidor web **Nginx** configurado com **HTTPS** usando um certificado digital autoassinado gerado via **OpenSSL** (X.509, RSA 2048 bits, validade de 365 dias e extensão SAN para `localhost` e `127.0.0.1`), com redirecionamento automático permanente (`301`) de HTTP para HTTPS.

> **Segurança:** A chave privada `certs/server.key` **não é incluída** neste repositório/pacote e está listada no `.gitignore`, conforme boas práticas de segurança e exigência da atividade. Para executar o ambiente localmente, gere novamente o par de chaves seguindo o passo 3 abaixo.

---

## Estrutura do Projeto

```text
https-lab/
├── docker-compose.yml
├── Dockerfile
├── .gitignore
├── README.md
├── nginx/
│   └── default.conf
├── html/
│   └── index.html
├── certs/
│   └── server.crt          # Certificado público (server.key omitido por segurança)
└── evidencias/
    └── inspecao_openssl.png
```

---

## Passos e Comandos (Windows / PowerShell + Docker Desktop)

### 1. Verificar o Docker

Com o Docker Desktop aberto e em execução, valide o ambiente no PowerShell:

```powershell
docker --version
docker compose version
docker run --rm hello-world
```

### 2. Criar a estrutura do projeto

```powershell
mkdir https-lab
cd https-lab
mkdir certs, nginx, html
```

### 3. Gerar o certificado autoassinado e a chave privada com OpenSSL

A partir da raiz do projeto (`https-lab`), crie a pasta `certs` (caso não exista) e execute o OpenSSL em um container temporário `alpine:3.22`:

```powershell
New-Item -ItemType Directory -Force -Path .\certs

docker run --rm --mount "type=bind,source=$((Get-Location).Path)\certs,target=/certs" alpine:3.22 sh -c 'apk add --no-cache openssl && openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /certs/server.key -out /certs/server.crt -subj "/CN=localhost" -addext "subjectAltName=DNS:localhost,IP:127.0.0.1"'
```

Para confirmar a criação dos arquivos `server.crt` e `server.key`:

```powershell
Get-ChildItem .\certs
```

### 4. Inspecionar o certificado gerado

```powershell
docker run --rm --mount "type=bind,source=$((Get-Location).Path)\certs,target=/certs,readonly" alpine:3.22 sh -c 'apk add --no-cache openssl >/dev/null && openssl x509 -in /certs/server.crt -noout -subject -issuer -dates -ext subjectAltName'
```

**Saída real obtida com OpenSSL 3.0.22 (ver também `evidencias/inspecao_openssl.png`):**

```text
subject=CN = localhost
issuer=CN = localhost
notBefore=Dec 28 21:49:30 2026 GMT
notAfter=Dec 28 21:49:30 2027 GMT
X509v3 Subject Alternative Name: 
    DNS:localhost, IP Address:127.0.0.1
```

### 5. Subir o ambiente com Docker Compose

```powershell
docker compose up -d --build
docker compose ps
docker compose logs nginx
```

### 6. Testes e validação

- **No navegador:**
  - `http://localhost:8080` → deve redirecionar (`301`) para `https://localhost:4433`
  - `https://localhost:4433` → exibe a página **"Servidor HTTPS funcionando!"** (com aviso esperado de certificado autoassinado)
- **Com `curl` no PowerShell:**
  ```powershell
  curl.exe -I http://localhost:8080
  curl.exe -k https://localhost:4433
  ```
- **Negociação TLS com OpenSSL:**
  ```powershell
  docker run --rm alpine:3.22 sh -c 'apk add --no-cache openssl >/dev/null && openssl s_client -connect host.docker.internal:4433 -servername localhost'
  ```

### 7. Encerrar o laboratório

```powershell
docker compose down
```

---

## Respostas às Questões da Atividade (Seção 12)

### 1. Qual é a diferença entre HTTP e HTTPS?
O **HTTP** (porta padrão `80`) transmite os dados em texto puro, sem criptografia nem validação de identidade do servidor, permitindo que terceiros interceptem ou alterem informações em trânsito (ataques *Man-in-the-Middle*). O **HTTPS** (porta padrão `443`) encapsula o HTTP dentro do protocolo **TLS** (*Transport Layer Security*), garantindo confidencialidade por criptografia, integridade dos dados transmitidos e autenticação da identidade do servidor por meio de certificado digital.

### 2. Qual é a função da chave privada e do certificado digital nessa configuração?
O **certificado digital (`server.crt`)** é público: o Nginx o apresenta ao navegador/cliente contendo a chave pública do servidor, os dados de identidade (`CN=localhost`), o período de validade e a extensão **SAN** (`DNS:localhost, IP:127.0.0.1`). A **chave privada (`server.key`)** é secreta e permanece apenas no servidor; ela é usada no *handshake* TLS para provar que o servidor é o legítimo dono do certificado apresentado e para viabilizar o estabelecimento seguro das chaves de sessão criptográficas.

### 3. O que significa dizer que um certificado é autoassinado?
Um certificado autoassinado é aquele assinado pela própria chave privada do emissor, sem a intervenção de uma Autoridade Certificadora (CA) externa. Na inspeção do certificado, isso fica evidente porque o campo `subject` (titular) e o campo `issuer` (emissor) possuem exatamente a mesma identidade (`CN = localhost`).

### 4. Por que o navegador apresenta um alerta ao acessar o servidor, mesmo com HTTPS configurado?
Porque navegadores e sistemas operacionais confiam apenas em certificados emitidos (direta ou indiretamente) por Autoridades Certificadoras presentes em sua lista local de raízes confiáveis (*trust store*). Como o certificado do laboratório foi autoassinado localmente com OpenSSL, o navegador não consegue validar a cadeia de confiança e exibe um alerta de segurança — embora a conexão ainda seja criptografada via TLS.

### 5. Qual é a diferença entre criptografar a comunicação e validar a identidade do servidor?
**Criptografar a comunicação** garante *confidencialidade*: impede que um observador na rede leia ou modifique os dados trocados. **Validar a identidade do servidor** garante *autenticidade*: assegura que você realmente está se comunicando com o servidor legítimo e não com um invasor se passando por ele. Um certificado autoassinado criptografa o tráfego, mas não valida a identidade perante clientes que não o tenham configurado manualmente como confiável.

### 6. Qual é o papel de uma Autoridade Certificadora (CA) na cadeia de confiança?
A **Autoridade Certificadora (CA)** atua como uma terceira parte confiável que verifica a identidade do solicitante (por exemplo, comprovando o controle de um domínio) antes de assinar digitalmente o certificado do servidor. Quando o navegador recebe o certificado, ele segue a cadeia de assinaturas até uma CA raiz reconhecida em seu armazenamento de confiança; se a assinatura for válida e o certificado estiver no prazo e compatível com o domínio acessado, o navegador estabelece a conexão sem alertas.

### 7. Por que a chave privada não deve ser compartilhada ou publicada no Git?
Porque quem obtiver a chave privada pode se passar legitimamente pelo servidor usando o mesmo certificado, quebrar a autenticidade da conexão e, dependendo da cifra/configuração de troca de chaves, até comprometer a confidencialidade do tráfego. Além disso, repositórios Git mantêm histórico de *commits*: mesmo após apagar o arquivo em um *commit* futuro, a chave permanece exposta no histórico e precisa ser revogada e substituída imediatamente.
