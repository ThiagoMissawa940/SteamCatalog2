# 🚀 Deploy no Vercel - Interface Web (MAIS FÁCIL)

## ✅ Método Mais Simples - Sem CLI

### 1️⃣ Preparar Repositório GitHub

**Primeiro, você precisa subir no GitHub:**

1. **Acesse**: https://github.com
2. **Faça login** ou crie conta
3. **Clique** no "+" → "New repository"
4. **Nome**: `streaming-catalog`
5. **Marque**: "Public"
6. **Clique**: "Create repository"

### 2️⃣ Upload dos Arquivos

1. **Na página do repositório**, clique "uploading an existing file"
2. **Arraste todos os arquivos**:
   - index.html
   - styles.css
   - script.js
   - README.md
   - package.json
   - vercel.json
3. **Escreva**: "Initial commit"
4. **Clique**: "Commit changes"

### 3️⃣ Deploy no Vercel

1. **Acesse**: https://vercel.com
2. **Clique**: "Sign up" ou "Login"
3. **Conecte com GitHub** (mais fácil)
4. **Autorize** o Vercel a acessar seus repositórios
5. **Clique**: "New Project"
6. **Selecione**: seu repositório `streaming-catalog`
7. **Clique**: "Import"
8. **Clique**: "Deploy"

### 4️⃣ Resultado

✅ **Deploy automático em poucos segundos!**

- URL gerada: `https://streaming-catalog-xxx.vercel.app`
- Deploy automático a cada commit no GitHub
- HTTPS gratuito
- CDN global

### 5️⃣ Configurar API Key

1. **Obter chave TMDB**:
   - https://www.themoviedb.org
   - Settings → API → Solicitar chave

2. **Editar no GitHub**:
   - Vá no seu repositório
   - Clique em `script.js`
   - Clique no ícone de lápis (editar)
   - Linha 2: mude `'SUA_CHAVE_API_AQUI'` pela sua chave
   - Commit changes

3. **Deploy automático**:
   - Vercel detecta a mudança
   - Redeploy automático
   - Site atualizado em 1-2 minutos

## 🎯 Por que Vercel é Melhor?

- ✅ **Deploy automático** a cada commit
- ✅ **Performance superior** (CDN global)
- ✅ **HTTPS gratuito**
- ✅ **Domínio personalizado** gratuito
- ✅ **Analytics** incluído
- ✅ **Preview** de cada branch

## 🔗 Links Importantes

- **Vercel**: https://vercel.com
- **GitHub**: https://github.com
- **TMDB API**: https://www.themoviedb.org/settings/api

## 📞 Problemas?

1. **Erro de build**: Verifique se todos os arquivos foram enviados
2. **Site não carrega filmes**: Confirme a API key no script.js
3. **404 Error**: Certifique-se que index.html está na raiz

**Seu site estará online em menos de 5 minutos! 🎬**

---

## 🚨 Alternativa Rápida

Se não quiser usar GitHub, use o **arquivo ZIP** que já foi criado:

1. **Netlify**: https://app.netlify.com/drop
2. **Arraste**: `streaming-catalog.zip`
3. **Pronto!** Site online em segundos