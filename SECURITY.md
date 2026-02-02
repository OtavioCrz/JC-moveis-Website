# Segurança do Site – JC Móveis

Este documento descreve as medidas de segurança aplicadas ao site e o que fazer ao hospedar na **Hostinger**.

---

## O que já está implementado

### 1. Meta tags de segurança (HTML)
- **Content-Security-Policy (CSP):** restringe de onde podem vir scripts, estilos, fontes e iframes, reduzindo risco de XSS e injeção de conteúdo.
- **Referrer-Policy:** controla quanto da URL é enviado em referrers, melhorando privacidade.
- **X-UA-Compatible:** modo de renderização consistente no IE (se ainda usado).

### 2. Sanitização de formulário (JavaScript)
- Entradas do formulário de orçamento são sanitizadas antes de ir para o WhatsApp:
  - Remoção de tags HTML (`<script>`, etc.).
  - Remoção de caracteres perigosos (`<`, `>`, `\`).
  - Limite de tamanho por campo (nome, e-mail, mensagem, etc.).
- Telefone validado (apenas 10 ou 11 dígitos).
- Uso de `noopener,noreferrer` ao abrir o WhatsApp, reduzindo risco de tabnabbing.

### 3. Arquivo `.htaccess` (Hostinger / Apache)
- **HTTPS forçado:** redirecionamento 301 de HTTP para HTTPS.
- **Headers de segurança:**
  - `X-Frame-Options: SAMEORIGIN` – proteção contra clickjacking.
  - `X-Content-Type-Options: nosniff` – evita MIME sniffing.
  - `Referrer-Policy` – controle de referrer.
  - `Permissions-Policy` – desativa recursos não usados (geolocalização, câmera, etc.).
  - `X-XSS-Protection` – filtro XSS em navegadores que suportam.
- **Arquivos sensíveis:** acesso negado a `.env`, `.git`, `.htpasswd`, `.log`, etc.
- **Pastas sensíveis:** bloqueio de acesso direto a `.git`, `node_modules`, `vendor` (se existirem).
- **Listagem de diretórios:** desativada (`Options -Indexes`).
- **Ocultar versão do servidor:** remoção de headers como `X-Powered-By` e `Server` quando possível.

---

## Checklist na Hostinger

Ao publicar o site na Hostinger:

1. **SSL/HTTPS**
   - Ativar SSL gratuito (Let’s Encrypt) no painel da Hostinger.
   - O `.htaccess` já redireciona HTTP → HTTPS; confirme que o certificado está ativo.

2. **Subir o `.htaccess`**
   - Enviar o arquivo `.htaccess` para a **raiz do site** (mesma pasta do `index.html`).
   - Sem ele, o redirecionamento HTTPS e os headers de segurança não serão aplicados.

3. **Permissões de arquivos**
   - Pastas: `755`.
   - Arquivos: `644`.
   - Não usar `777` em produção.

4. **Painel Hostinger**
   - Senha forte e, se possível, autenticação em dois fatores.
   - Manter FTP/cPanel e PHP (se usar) atualizados.

5. **Backups**
   - Configurar backups automáticos no painel da Hostinger e testar restauração de vez em quando.

6. **Domínio e DNS**
   - Apontar o domínio para o servidor da Hostinger e garantir que o acesso principal seja por HTTPS (www ou não-www, conforme preferir).

---

## Limitações (site estático)

- O site **não tem banco de dados** nem painel de administração; isso reduz superfície de ataque.
- Dados do formulário **não são salvos no servidor**: vão direto para o WhatsApp.
- Não há login nem área restrita; as recomendações acima focam em **conteúdo estático + formulário + hospedagem**.

---

## Se adicionar PHP ou backend no futuro

- Nunca colocar senhas ou chaves em arquivos versionados (use variáveis de ambiente ou config fora do repositório).
- Validar e sanitizar todas as entradas no servidor (não confiar só no JavaScript).
- Usar prepared statements em qualquer banco de dados.
- Manter PHP e extensões atualizados no painel da Hostinger.

---

## Resumo

| Medida              | Onde está                    |
|---------------------|------------------------------|
| CSP e Referrer      | `<head>` do `index.html`     |
| Sanitização do form | `js/main.js`                 |
| HTTPS + headers     | `.htaccess`                  |
| Bloqueio de arquivos sensíveis | `.htaccess`         |

Seguindo este guia e o checklist na Hostinger, o site fica bem protegido para um site estático de marcenaria.
