# AuthJWT — notas de estudo sobre JSON Web Token

> **Estado:** repositório de estudo (out/2025). Não é uma aplicação: são as minhas anotações sobre JWT, escritas enquanto eu estudava autenticação para APIs REST.
>
> **Onde apliquei depois:** autenticação com Spring Security + JWT no StockPro (Java/Spring Boot) e SimpleJWT no EduMangue (Django/DRF). Este material é a base teórica por trás dessas implementações.

## Definição

JWT (JSON Web Token) é um padrão aberto (RFC 7519) que define uma forma compacta e autocontida de transmitir informações com segurança entre partes como um objeto JSON. Essas informações podem ser verificadas e confiáveis porque são assinadas digitalmente.

## 🎯 Para que serve?

Os JWTs são principalmente usados para:

- **Autenticação**: Depois que um usuário faz login, cada requisição subsequente incluirá o JWT, permitindo ao usuário acessar rotas, serviços e recursos permitidos por aquele token
- **Troca de Informações**: Como os JWTs podem ser assinados, você pode ter certeza de que os remetentes são quem dizem ser e que o conteúdo não foi adulterado

## 📦 Estrutura do JWT

Um JWT é composto por três partes separadas por pontos (`.`):

```
xxxxx.yyyyy.zzzzz
```

### 1. Header (Cabeçalho)

O cabeçalho normalmente consiste em duas partes:

- **typ**: Tipo do token (JWT)
- **alg**: Algoritmo de hash usado (HMAC, SHA256, RSA, etc.)

**Exemplo:**
```json
{
  "alg": "HS256",
  "typ": "JWT"
}
```

Este JSON é então codificado em **Base64Url** para formar a primeira parte do JWT.

### 2. Payload (Carga Útil)

O payload contém as claims (declarações). Claims são afirmações sobre uma entidade (normalmente o usuário) e dados adicionais.

Existem três tipos de claims:

#### Registered Claims (Claims Registradas)
São claims predefinidas, não obrigatórias, mas recomendadas:

- **iss** (issuer): Emissor do token
- **sub** (subject): Assunto do token (geralmente o ID do usuário)
- **aud** (audience): Destinatário do token
- **exp** (expiration time): Tempo de expiração
- **nbf** (not before): Token não é válido antes deste tempo
- **iat** (issued at): Momento em que o token foi emitido
- **jti** (JWT ID): Identificador único do token

#### Public Claims (Claims Públicas)
Podem ser definidas por quem usa o JWT, mas devem ser registradas no IANA JWT Registry ou usar um nome resistente a colisões.

#### Private Claims (Claims Privadas)
Claims customizadas criadas para compartilhar informações específicas entre partes que concordam em usá-las.

**Exemplo:**
```json
{
  "sub": "1234567890",
  "name": "João Silva",
  "role": "admin",
  "iat": 1516239022,
  "exp": 1516242622
}
```

O payload é então codificado em **Base64Url** para formar a segunda parte do JWT.

⚠️ **IMPORTANTE**: Não coloque informações sensíveis no payload, pois ele pode ser facilmente decodificado!

### 3. Signature (Assinatura)

Para criar a assinatura, você precisa:

1. Pegar o header codificado
2. Pegar o payload codificado
3. Uma chave secreta
4. O algoritmo especificado no header

**Exemplo com HMAC SHA256:**
```
HMACSHA256(
  base64UrlEncode(header) + "." +
  base64UrlEncode(payload),
  secret
)
```

A assinatura é usada para verificar que o remetente do JWT é quem diz ser e para garantir que a mensagem não foi alterada ao longo do caminho.

## 🔄 Como o JWT Funciona?

### Fluxo de Autenticação

```
1. Cliente faz login com usuário/senha
   │
   ├──> Servidor valida credenciais
   │
   ├──> Servidor gera JWT
   │
   └──> Servidor retorna JWT ao cliente

2. Cliente armazena o JWT (memória, sessionStorage, etc.)

3. Cliente envia JWT em requisições subsequentes
   │
   └──> Header: Authorization: Bearer <token>

4. Servidor valida JWT
   │
   ├──> Verifica assinatura
   │
   ├──> Verifica expiração
   │
   └──> Concede ou nega acesso
```

### Exemplo Visual

```
┌─────────────┐                  ┌─────────────┐
│   Cliente   │                  │   Servidor  │
└──────┬──────┘                  └──────┬──────┘
       │                                │
       │  POST /login                   │
       │  { user, password }            │
       │ ─────────────────────────────> │
       │                                │
       │                        ┌───────┴───────┐
       │                        │ Valida usuário│
       │                        │ Gera JWT      │
       │                        └───────┬───────┘
       │                                │
       │  { token: "xxx.yyy.zzz" }     │
       │ <───────────────────────────── │
       │                                │
   ┌───┴────┐                           │
   │Armazena│                           │
   │  JWT   │                           │
   └───┬────┘                           │
       │                                │
       │  GET /api/protected            │
       │  Authorization: Bearer xxx..   │
       │ ─────────────────────────────> │
       │                                │
       │                        ┌───────┴───────┐
       │                        │ Valida JWT    │
       │                        │ Verifica exp  │
       │                        └───────┬───────┘
       │                                │
       │  { data: "Protected content" } │
       │ <───────────────────────────── │
       │                                │
```

## ✅ Vantagens do JWT

### 1. **Stateless (Sem Estado)**
O servidor não precisa armazenar sessões. Toda informação necessária está no token.

### 2. **Escalabilidade**
Como não há necessidade de armazenar sessões no servidor, é fácil escalar horizontalmente.

### 3. **Múltiplas Plataformas**
Funciona em qualquer plataforma (web, mobile, desktop).

### 4. **Performance**
Não há necessidade de consultar banco de dados para validar cada requisição.

### 5. **Compatibilidade**
Baseado em JSON, funciona em qualquer linguagem.

### 6. **Self-contained**
Contém todas as informações necessárias sobre o usuário.

## ❌ Desvantagens e Cuidados

### 1. **Tamanho**
JWTs são maiores que session IDs, aumentando o tráfego de rede.

### 2. **Não pode ser Revogado Facilmente**
Uma vez emitido, o token é válido até expirar. Para revogação, você precisa implementar uma blacklist.

### 3. **Dados Expostos**
O payload pode ser facilmente decodificado. Nunca armazene informações sensíveis!

### 4. **XSS Vulnerável**
Se armazenado no localStorage, está vulnerável a ataques XSS.

### 5. **Overhead**
Para cada requisição, o token completo é enviado.

## 🔒 Boas Práticas de Segurança

### 1. **Use HTTPS**
Sempre transmita JWTs sobre HTTPS para prevenir interceptação.

### 2. **Defina Expiração Curta**
```json
{
  "exp": 1516239022  // 15 minutos a 1 hora
}
```

### 3. **Use Refresh Tokens**
Implemente um sistema de refresh tokens para renovar tokens expirados sem fazer novo login.

### 4. **Valide Claims**
Sempre valide `exp`, `iss`, `aud` no servidor.

### 5. **Chave Secreta Forte**
Use chaves secretas longas e complexas (mínimo 256 bits).

### 6. **Não Armazene Dados Sensíveis**
Nunca coloque senhas, números de cartão de crédito, etc., no payload.

### 7. **Implemente Rate Limiting**
Proteja endpoints de login contra ataques de força bruta.

### 8. **Use Algoritmos Seguros**
Prefira RS256 (RSA) ao invés de HS256 (HMAC) para maior segurança.

## 🆚 JWT vs Session

| Aspecto | JWT | Session |
|---------|-----|---------|
| **Armazenamento** | Cliente | Servidor |
| **Escalabilidade** | Excelente | Limitada |
| **Revogação** | Difícil | Fácil |
| **Tamanho** | Maior | Menor |
| **Segurança** | Depende da implementação | Mais controlável |
| **Complexidade** | Média | Baixa |

## 💻 Exemplo de Código

### Gerando um JWT (Node.js)

```javascript
const jwt = require('jsonwebtoken');

// Criar token
const token = jwt.sign(
  { 
    userId: 123,
    username: 'joao',
    role: 'admin'
  },
  process.env.JWT_SECRET // nunca hardcode o segredo,
  { 
    expiresIn: '1h',
    issuer: 'meuapp.com'
  }
);

console.log(token);
```

### Verificando um JWT

```javascript
const jwt = require('jsonwebtoken');

try {
  const decoded = jwt.verify(
    token, 
    process.env.JWT_SECRET // nunca hardcode o segredo
  );
  console.log(decoded);
  // { userId: 123, username: 'joao', role: 'admin', iat: ..., exp: ... }
} catch(error) {
  console.error('Token inválido:', error.message);
}
```

## 🛠️ Ferramentas Úteis

- **[jwt.io](https://jwt.io/)**: Decodificador e debugger online
- **[jsonwebtoken](https://www.npmjs.com/package/jsonwebtoken)**: Biblioteca Node.js
- **[PyJWT](https://pyjwt.readthedocs.io/)**: Biblioteca Python
- **[java-jwt](https://github.com/auth0/java-jwt)**: Biblioteca Java

## 📚 Referências

- [RFC 7519 - JSON Web Token](https://tools.ietf.org/html/rfc7519)
- [JWT.io Introduction](https://jwt.io/introduction)
- [OWASP JWT Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/JSON_Web_Token_for_Java_Cheat_Sheet.html)

## 🎓 Quando Usar JWT?

### ✅ Use JWT quando:
- Você precisa de autenticação stateless
- Está construindo uma API RESTful
- Precisa de single sign-on (SSO)
- Tem múltiplas aplicações/microsserviços
- Precisa de escalabilidade horizontal

### ❌ Evite JWT quando:
- Precisa revogar tokens frequentemente
- Trabalha com dados muito sensíveis
- A aplicação é pequena e simples
- Sessões tradicionais são suficientes

---

**JWT é uma ferramenta poderosa, mas use com responsabilidade e seguindo as melhores práticas de segurança! 🔐**
