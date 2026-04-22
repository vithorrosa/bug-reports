[bug-report.md](https://github.com/user-attachments/files/26951771/bug-report.md)
# bug-reports
Relatórios de bugs documentados — projetos práticos de QA
# BUG-001 — Mensagem de erro genérica no login inválido

---

## Informações Gerais

| Campo | Detalhe |
|---|---|
| **ID** | BUG-001 |
| **Data** | 2024-01 |
| **Testado por** | Vitor Rosa |
| **Ambiente** | Chrome 120 / Windows 11 |
| **Severidade** | 🟡 Médio |
| **Status** | Documentado |

---

## Descrição

Ao inserir credenciais inválidas no formulário de login, o sistema exibe uma mensagem de erro genérica que não orienta o usuário sobre o que está incorreto — email ou senha.

---

## Pré-condição

- Usuário não cadastrado ou com senha incorreta
- Acesso à página de login da aplicação

---

## Passos para Reproduzir

1. Acessar a página de login
2. Inserir um email válido no campo "Email"
3. Inserir uma senha incorreta no campo "Senha"
4. Clicar no botão "Entrar"

---

## Resultado Obtido

> ❌ "Erro ao fazer login."

Mensagem genérica, sem indicar se o problema é no email ou na senha.

---

## Resultado Esperado

> ✅ "Email ou senha incorretos. Verifique suas credenciais e tente novamente."

Mensagem clara, sem expor qual campo está errado (boa prática de segurança), mas orientando o usuário.

---

## Impacto

- Usuário sem clareza sobre o que corrigir
- Possível abandono da tela de login
- Experiência degradada, especialmente para novos usuários

---

## Evidências

> 📸 *Inserir print da tela com o erro aqui*

---

## Observações

Do ponto de vista de segurança, não é recomendado especificar se o email ou a senha está errado separadamente, pois isso facilita ataques de enumeração de usuários. A mensagem esperada acima já considera essa boa prática.
