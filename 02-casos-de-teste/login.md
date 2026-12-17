
# Casos de Teste — Login

## 1. Objetivo

Validar o funcionamento da autenticação de usuários na aplicação The Internet.

## 2. Ambiente

- Aplicação: The Internet
- Funcionalidade: Form Authentication
- URL: https://the-internet.herokuapp.com/login
- Tipo: Teste manual funcional

## 3. Casos de Teste

### CT001 — Login com credenciais válidas

**Objetivo:** Verificar se o usuário consegue acessar o sistema com credenciais corretas.

**Pré-condição:** Estar na página de login.

**Passos:**
1. Informar um usuário válido.
2. Informar uma senha válida.
3. Clicar no botão Login.


**Resultado esperado:** O sistema deve permitir o acesso e apresentar a página autenticada.

**Resultado obtido:** O sistema permitiu o acesso, apresentou a página Área Segura e exibiu a identificação do usuário.

**Status:** PASSOU.

**Evidência:** CT001-login-sucesso.png


---

### CT002 — Login com usuário inválido

**Objetivo:** Verificar o comportamento com usuário incorreto.

**Passos:**
1. Informar um usuário inválido.
2. Informar uma senha válida.
3. Clicar em Login.


**Resultado esperado:** O sistema deve impedir o acesso e apresentar uma mensagem de erro.

**Resultado obtido:** O sistema impediu o acesso, permaneceu na página de login e apresentou a mensagem "Seu nome de usuário é inválido!".

**Status:** PASSOU.

**Evidência:** CT002-usuario-invalido.png

---

### CT003 — Login com senha inválida

**Objetivo:** Verificar o comportamento com senha incorreta.

**Passos:**
1. Informar um usuário válido.
2. Informar uma senha inválida.
3. Clicar em Login.


**Resultado esperado:** O sistema deve impedir o acesso e apresentar uma mensagem de erro.

**Resultado obtido:** O sistema impediu o acesso, permaneceu na página de login e apresentou a mensagem "Sua senha é inválida!".

**Status:** PASSOU.

**Evidência:** CT003-senha-invalida.png


---

### CT004 — Login com campos vazios

**Objetivo:** Verificar a validação dos campos obrigatórios.

**Passos:**
1. Deixar o campo de usuário vazio.
2. Deixar o campo de senha vazio.
3. Clicar em Login.


**Resultado esperado:** O sistema deve impedir o acesso e manter o usuário fora da área segura.

**Resultado obtido:** O sistema impediu o acesso, permaneceu na página de login e apresentou a mensagem "Seu nome de usuário é inválido!".

**Observação:** A aplicação não apresentou uma mensagem específica de preenchimento obrigatório.

**Status:** PASSOU.

**Evidência:** CT004-campos-vazios.png


---

### CT005 — Logout

**Objetivo:** Verificar se o usuário consegue encerrar sua sessão.

**Pré-condição:** Estar autenticado no sistema.

**Passos:**
1. Acessar a página autenticada.
2. Clicar em Logout.

**Resultado esperado:** O sistema deve encerrar a sessão e retornar à página de login.

**Status:** Não executado.

## 4. Observações

Os casos serão executados manualmente.
Os resultados reais e as evidências serão adicionados após a execução dos testes.
