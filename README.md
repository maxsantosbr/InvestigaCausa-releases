# 📋 InvestigaCausa — Investigação e Análise de Acidentes do Trabalho

Software desktop para registro e investigação de acidentes e eventos adversos do trabalho (incluindo fatalidades), com modo guiado, cadastro de vítimas, nível de análise conforme o Guia de Análise de Acidentes de Trabalho do MTE e proteção dos dados sensíveis por criptografia. 100% offline, banco de dados local.

## ✨ Funcionalidades

### 📊 Painel e Controle
- Lista de casos com colunas de andamento (Vítimas e Fase 1), com ícones coloridos de situação
- Resumo do caso ao selecionar, com atalhos para Vítimas e Investigar
- Indicação de pendências: vítima obrigatória em acidente com lesão, de trajeto, doença ocupacional ou óbito
- Contagem de casos exibidos e ordenação clicável em todas as colunas
- Arquivamento de casos (arquivar e desarquivar), sem perder nenhuma informação

### 🏢 Cadastros
- **Empresas** — razão social e CNPJ (numérico e alfanumérico, com validação e verificação de duplicidade), inativar e reativar
- **Casos** — empresa, título, data e hora do evento, tipo de evento, local, descrição, ocorrência de óbito, pior consequência e probabilidade
- **Vítimas** — nome, CPF (validado e sem duplicidade no mesmo caso), data de nascimento, sexo, matrícula, categoria, função e observações

### 📚 Investigação
- **Modo guiado** — o usuário é orientado em cada etapa da investigação
- **Fase 1 em assistente de 4 etapas:**
  - Relato cronológico (antes, durante e depois do evento)
  - Atividade em execução
  - Providências imediatas
  - Preservação de evidências
- Marcação automática de andamento (pendente, em andamento ou concluída)

### 📜 Classificação do Evento
- Nível de análise calculado automaticamente (pior consequência × probabilidade), conforme o Guia de Análise de Acidentes de Trabalho do MTE
- Indicação de óbito (fatalidade), tratada dentro do mesmo fluxo dos demais acidentes e eventos adversos

### 📈 Consultas e Busca
- Busca por título, empresa ou **nome do acidentado**
- Filtros: Todos, Com pendências, Concluídos e Arquivados
- Busca sem distinção de maiúsculas e acentos

### 🔐 Segurança e Privacidade
- Login com senha (um usuário por instalação)
- Criptografia dos dados sensíveis: dados pessoais das vítimas e textos dos casos
- Chave de recuperação de 30 caracteres, exibida uma única vez, para o caso de esquecer a senha
- Alterar senha e gerar nova chave de recuperação pelas Configurações
- Botão **Sair**: bloqueia os dados e volta para a tela de login
- Todos os dados ficam no seu computador, sem servidor e sem nuvem

### ⚙️ Personalização e Atualizações
- Tamanho da letra (100%, 125% ou 150%) com prévia
- 8 temas de cores (Claro, Escuro, Arc, Nord, Solarized e Dracula), com troca imediata, sem reiniciar
- **Verificar atualizações** direto no menu lateral, com download e instalação guiados

## 📋 Base Técnica e Referências

O sistema foi desenvolvido a partir das seguintes referências:

- Guia de Análise de Acidentes de Trabalho (MTE) — nível de análise
- NR-01 (Disposições gerais e gerenciamento de riscos)
- ABNT NBR 14280 (Cadastro de acidente do trabalho)
- ABNT NBR 18801 (Sistema de gestão da segurança e saúde no trabalho)

## ⚙️ Requisitos Mínimos de Instalação

### Sistema Operacional
**Windows 10 ou 11 (64-bit)** — obrigatório

### Hardware Mínimo

| Componente | Mínimo | Recomendado |
|---|---|---|
| Processador | CPU x64 (2 cores) | 4+ cores |
| Memória RAM | 4 GB | 8 GB |
| Espaço em disco | 150 MB | 500 MB |
| Resolução | 900×600 | 1920×1080 |

### Software Necessário

| Software | Versão | Observação |
|---|---|---|
| Java | 21 | **Já embutido no instalador** — não precisa instalar |

### O que você NÃO precisa instalar
- ❌ Java (já vem junto)
- ❌ Banco de dados (SQLite embutido)
- ❌ Servidor web
- ❌ Python
- ❌ Navegador web

## 📥 Instalação

1. Baixe o **InvestigaCausa.exe** na seção [Releases](https://github.com/maxsantosbr/investigaCausa-releases/releases)
2. Execute o instalador (se o Windows exibir o aviso "Fornecedor desconhecido", clique em **Executar**)
3. Conclua a instalação e inicie o software

### Primeiro acesso
1. Ao abrir pela primeira vez, **crie a sua senha**
2. O sistema exibirá a **chave de recuperação** (30 caracteres) uma única vez. Anote e guarde em local seguro
3. ⚠️ Sem a senha e sem a chave de recuperação, os dados protegidos **não podem ser recuperados**

### Primeiros passos
1. **Cadastre a empresa** — menu **Empresas**
2. **Cadastre o caso** — menu **Casos** > **Novo caso** (empresa, data do evento, tipo de evento, descrição)
3. **Cadastre as vítimas** — selecione o caso e clique em **Vítimas**
4. **Investigue** — selecione o caso e clique em **Investigar** (modo guiado, Fase 1)
5. **Acompanhe o andamento** — use o resumo do caso, a busca e os filtros
6. **Ajuste o programa** — menu **Configurações** (tema, tamanho da letra e segurança)

## 🖥️ Como Funciona

```
┌─────────────────────────────────────────────────────┐
│ InvestigaCausa                                      │
│                                                     │
│ Cadastros: Empresa → Caso → Vítimas                 │
│                                                     │
│ Nível: Consequência x Probabilidade → Guia MTE      │
│                                                     │
│ Investigação: Modo guiado → Fase 1 (4 etapas)       │
│                                                     │
│ Andamento: Resumo do caso → Busca e filtros         │
│                                                     │
│ Banco: SQLite local, campos sensíveis cifrados      │
│ Dados: %APPDATA%\InvestigaCausa                     │
└─────────────────────────────────────────────────────┘
```

## 📋 Notas Importantes

- Uso conforme o EULA exibido durante a instalação
- O InvestigaCausa é uma **ferramenta de apoio**: a análise, as conclusões e as providências da investigação são de responsabilidade do usuário
- Todo o processamento é local — seus dados nunca saem do seu computador (a internet só é usada ao verificar atualizações)
- Backup recomendado: copie periodicamente a pasta de dados (`%APPDATA%\InvestigaCausa`) e antes de atualizar o software
- Em desenvolvimento: tabelas de classificação (NBR 14280 e eSocial), cadastro dos dados do evento S-2210 (somente cadastro, sem envio ao eSocial) e as demais fases do modo guiado

## 🔗 Links

- **Download:** [Releases](https://github.com/maxsantosbr/investigaCausa-releases/releases)
- **Suporte:** suporte@ultracipa.com.br
- **Licença:** EULA (exibido durante a instalação)

---

*InvestigaCausa v1.0.0 — Desenvolvido por Maxwell Souza dos Santos*
