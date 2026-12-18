
# Relatório de Testes — Sistema de Login

## 1. Identificação

- Projeto: Testes Manuais — Sistema de Login
- Aplicação: The Internet
- Funcionalidade: Autenticação de usuários
- Tipo de teste: Teste funcional manual
- Ambiente: Navegador Google Chrome

## 2. Objetivo

Registrar os resultados da execução dos casos de teste relacionados ao processo de autenticação, validação de credenciais e encerramento de sessão.

## 3. Resumo da execução

| Indicador | Resultado |
|---|---|
| Total de casos executados | 5 |
| Casos aprovados | 5 |
| Casos reprovados | 0 |
| Casos bloqueados | 0 |

## 4. Resultados dos testes

| ID | Cenário | Resultado |
|---|---|---|
| CT001 | Login com credenciais válidas | Passou |
| CT002 | Login com usuário inválido | Passou |
| CT003 | Login com senha inválida | Passou |
| CT004 | Login com campos vazios | Passou |
| CT005 | Logout e validação de acesso | Passou |

## 5. Observações

Durante a execução do CT005, foi observado que o botão voltar do navegador permitiu visualizar uma página anteriormente acessada.

Após atualização da página e realização de testes complementares em janela anônima, foi verificado que o acesso direto à área protegida exige autenticação.

## 6. Conclusão

Os cinco casos de teste foram executados e apresentaram os resultados esperados.

A execução permitiu validar o fluxo de autenticação, as mensagens de erro, o encerramento da sessão e a proteção de acesso à área restrita.

## 7. Evidências

As evidências visuais estão disponíveis na pasta:

../04-evidencias/
