# CineVerse Mobile - Configuração do Firebase

Este app usa **Firebase Realtime Database** para sincronizar comentários em tempo real entre todos os usuários e computadores.

## ⚠️ IMPORTANTE: Você PRECISA configurar o Firebase

O app **NÃO funciona** sem configurar o Firebase. Os comentários precisam de um backend real na nuvem.

---

## 🔧 Passo a Passo para Configurar Firebase

### 1️⃣ Criar Projeto Firebase

1. Acesse [Firebase Console](https://console.firebase.google.com/)
2. Clique em **"Criar projeto"**
3. Nome do projeto: `cineverse-forum`
4. Aceite os termos e clique em **"Continuar"**
5. Desabilite Google Analytics (opcional) e clique em **"Criar projeto"**

### 2️⃣ Criar Realtime Database

1. No painel do Firebase, clique em **"Realtime Database"** (no menu esquerdo)
2. Clique em **"Criar banco de dados"**
3. Escolha localização: **South America (São Paulo)** ou a mais próxima de você
4. Modo de segurança: **Iniciar em modo de teste**
5. Clique em **"Ativar"**

### 3️⃣ Obter Credenciais Firebase

1. Clique em **"Configurações do Projeto"** (ícone de engrenagem no canto superior direito)
2. Vá para a aba **"Geral"**
3. Procure por **"Seu aplicativo web"** e clique em **"</>"**
4. Copie o código de configuração que aparece

Você verá algo assim:
```javascript
const firebaseConfig = {
  apiKey: "AIzaSyBfQzVPJ2K3L4M5N6O7P8Q9R0S1T2U3V4W",
  authDomain: "cineverse-forum.firebaseapp.com",
  databaseURL: "https://cineverse-forum-default-rtdb.firebaseio.com",
  projectId: "cineverse-forum",
  storageBucket: "cineverse-forum.appspot.com",
  messagingSenderId: "123456789012",
  appId: "1:123456789012:web:abcdef1234567890"
};
```

### 4️⃣ Atualizar app.js com Suas Credenciais

1. Abra o arquivo `app.js` neste projeto
2. Procure por `const firebaseConfig = {` (está no início do arquivo)
3. **Substitua TODOS os valores** pelas credenciais que você copiou do Firebase
4. **Salve o arquivo**

### 5️⃣ Configurar Regras de Segurança (Modo Teste)

1. No Firebase Console, vá para **"Realtime Database"**
2. Clique na aba **"Regras"**
3. Substitua o conteúdo por:

```json
{
  "rules": {
    "comentarios": {
      ".read": true,
      ".write": true
    }
  }
}
```

4. Clique em **"Publicar"**

⚠️ **Nota**: Isso permite que qualquer um leia e escreva comentários (modo teste). Para produção, implemente autenticação adequada.

---

## ✅ Testando o Firebase

1. Abra o app em dois navegadores/computadores diferentes
2. Faça login com usuários diferentes (ex: `joazinho23` e `lucas2000`)
3. Abra o mesmo filme em ambos
4. Adicione um comentário em um dos navegadores
5. **O comentário deve aparecer instantaneamente no outro navegador** ✨

Se não aparecer:
- Verifique se o Firebase está configurado corretamente
- Abra o console do navegador (F12) e procure por erros
- Verifique se as regras de segurança estão corretas

---

## 📱 Como Usar o App

### Login/Cadastro
- Clique em **"Cadastre-se"** para criar uma nova conta
- Use um nome de usuário (ex: `joazinho23`)
- Depois faça login

### Navegar no Catálogo
- Clique em **"Catálogo"** para ver todos os filmes
- Use a pesquisa para encontrar um filme específico
- Filtre por categoria

### Adicionar Comentários
1. Clique em um filme para abrir o modal
2. Role até a seção **"Comentários"**
3. Digite seu comentário
4. Clique em **"Enviar"**
5. Seu comentário aparecerá instantaneamente para todos os usuários!

### Ver Seus Comentários
- Clique na aba **"Comentários"** para ver todos os seus comentários
- Você pode remover seus próprios comentários clicando em **"✖"**

### Favoritos e Assistir Depois
- Clique em **"❤️ Favoritar"** para adicionar aos favoritos
- Clique em **"⏰ Assistir Depois"** para adicionar à sua lista
- Esses dados são salvos localmente (apenas no seu navegador)

---

## 🐛 Troubleshooting

### "Erro ao enviar comentário"
- Verifique se o Firebase está configurado corretamente em `app.js`
- Abra o console (F12) e procure por mensagens de erro
- Verifique sua conexão com a internet

### Comentários não sincronizam entre computadores
- Verifique se o Firebase está configurado em ambos os computadores
- Certifique-se de que as regras de segurança estão corretas
- Recarregue a página

### "Usuário não encontrado"
- Você precisa criar uma conta primeiro clicando em **"Cadastre-se"**
- Use um nome de usuário único

### Não consigo criar conta
- O nome de usuário já existe
- Tente outro nome de usuário
- O nome de usuário deve ter pelo menos 3 caracteres
- A senha deve ter pelo menos 4 caracteres

---

## 📚 Estrutura dos Dados no Firebase

Os comentários são salvos assim no Firebase:

```
comentarios/
  filme_1/
    -comentarioId1: {
      usuario: "joazinho23",
      texto: "Que filme incrível!",
      data: "09/06/2026 19:30",
      timestamp: 1717965000000
    }
    -comentarioId2: {
      usuario: "lucas2000",
      texto: "Concordo!",
      data: "09/06/2026 19:31",
      timestamp: 1717965060000
    }
  filme_2/
    ...
```

---

## 🔐 Segurança (Importante para Produção)

O modo teste permite que qualquer um leia e escreva dados. Para um app em produção, você deve:

1. Implementar autenticação Firebase
2. Criar regras de segurança que validem o usuário
3. Limitar quem pode escrever/ler dados

Exemplo de regra mais segura:
```json
{
  "rules": {
    "comentarios": {
      ".read": true,
      ".write": "auth != null",
      "$filmeId": {
        ".validate": "newData.hasChildren(['usuario', 'texto', 'data', 'timestamp'])"
      }
    }
  }
}
```

---

## 📞 Suporte

Se tiver dúvidas:
1. Verifique este README
2. Abra o console do navegador (F12) para ver erros
3. Verifique a [Documentação do Firebase](https://firebase.google.com/docs)

Divirta-se! 🎬🍿
