# 🗺️ Atento PA Map

Sistema de mapeamento visual de Pontos de Atendimento (PAs) para o callcenter **Atento**. Permite visualizar em tempo real o status de todas as PAs organizadas por setor e espinha, com suporte a chamados técnicos e painel de administração.

---

## 📋 Sobre o Projeto

O Atento PA Map é uma aplicação web single-page (HTML, CSS e JavaScript puro) desenvolvida para facilitar o gerenciamento e a visualização do estado das estações de trabalho do callcenter. O sistema reflete o layout físico real do ambiente, com espinhas de dois lados (Frente e Fundo) organizadas por setor.

---

## 🏗️ Estrutura do Ambiente

| Item | Quantidade |
|---|---|
| Setores | 3 (A1, B1, C2) |
| Espinhas por setor | 12 |
| PAs por lado da espinha | 10 |
| **Total de PAs** | **720** |

Cada espinha possui duas fileiras de PAs dispostas frente a frente, identificadas como **Frente** e **Fundo**.

---

## ✅ Funcionalidades

### Mapa Visual
- Visualização de todas as 720 PAs organizadas por setor e espinha
- Cores dinâmicas indicando o status de cada PA:
  - 🟢 **Verde** — PA normal, em operação
  - 🟡 **Amarelo** (pulsante) — Chamado moderado aberto
  - 🔴 **Vermelho** (pulsante) — Chamado crítico aberto
  - ⚪ **Cinza** — PA livre / desocupada
- Barra de miniatura por espinha para visualização rápida sem precisar expandir
- Espinhas expansíveis/recolhíveis com clique no cabeçalho
- Contador geral de PAs por status no topo da tela

### Informações por PA
Ao clicar em qualquer PA, um painel lateral exibe:
- Status atual com badge colorido
- Número do chamado em destaque (quando houver)
- Localização: setor, espinha, fileira e posição
- Ativo da Máquina (ex: `A123456`)
- Ativo do Monitor (ex: `A654321`)
- Ponto de Rede (ex: `012`)

### Busca
- Campo de busca em tempo real por número da PA (ex: `042`) ou número de chamado (ex: `INC0012345`)
- PAs não correspondentes são desfocadas visualmente

### Aba Lista
- Tabela completa com todas as 720 PAs
- Colunas: PA, Localização, Máquina, Monitor, Rede, Status, Chamado

### Painel de Administração
Acessível via login com senha, permite:
- Editar os ativos de qualquer PA (máquina, monitor, ponto de rede)
- Abrir chamados moderados ou críticos com número do chamado
- Resolver chamados (retorna PA ao status normal)
- Todas as alterações refletem imediatamente no mapa

---

## 🔐 Acesso de Administrador

Clique no botão **Admin** no canto superior direito e insira a senha.

> **Senha padrão:** `admin123`

Para alterar a senha, abra o arquivo `index.html` em qualquer editor de texto e localize a linha:

```js
const ADMIN_PASSWORD = 'admin123';
```

Substitua `admin123` pela senha desejada e salve o arquivo.

---

## 🚀 Como Usar

### Localmente
Basta abrir o arquivo `index.html` diretamente no navegador. Não requer instalação, servidor ou conexão com a internet.

### GitHub Pages
1. Crie um repositório público no [GitHub](https://github.com)
2. Faça upload do `index.html`
3. Vá em **Settings → Pages**
4. Selecione a branch `main` e a pasta `/ (root)`
5. Aguarde 1–2 minutos e acesse:
   ```
   https://seu-usuario.github.io/nome-do-repositorio/
   ```

---

## 🛠️ Tecnologias Utilizadas

- **HTML5** — estrutura da aplicação
- **CSS3** — estilização, animações e tema claro/escuro automático
- **JavaScript (Vanilla)** — lógica, estado e interatividade
- Sem dependências externas — funciona 100% offline

---

## 📁 Estrutura de Arquivos

```
atento-pa-map/
└── index.html   ← aplicação completa (tudo em um único arquivo)
```

---

## ⚠️ Observações

- Os dados das PAs são **gerados aleatoriamente** ao carregar a página (simulação). Alterações feitas durante a sessão são perdidas ao recarregar.
- Para persistência de dados entre sessões, é necessária integração com banco de dados ou backend.
- O sistema suporta tema escuro automaticamente, de acordo com as preferências do sistema operacional do usuário.

---

## 📄 Licença

Projeto interno — Atento. Todos os direitos reservados.
