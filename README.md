# Plugins da Lumetra para o Claude

Agentes de empresa da Lumetra no Claude: cada pessoa usa o próprio
Claude, e o agente traz os dados, as notas e os procedimentos da empresa, filtrados pelo login dela.

| Plugin | O que é |
|---|---|
| `sottile-demo` | Demonstração com uma empresa fictícia (casa de alto padrão): clientes, pedidos, estoque, títulos, notas e procedimentos, com permissões por pessoa. |

O acesso é liberado pela Lumetra para cada e-mail Google. Sem liberação, o login é recusado.

## Instalar

### Claude Code

```
claude plugin marketplace add Lumetra-Company/lumetra-plugins
claude plugin install sottile-demo@lumetra
```

Depois, no Claude Code: `/mcp` → `plugin:sottile-demo:sottile-demo` → Authenticate → entre com o Google.

### Claude Desktop

Configurações → **Plugins** → **Adicionar → Adicionar marketplace** → cole
`Lumetra-Company/lumetra-plugins` → **Sincronizar**. O Claude avisa para só adicionar marketplaces de
confiança: é o aviso padrão. No plugin **Sottile demo**, clique em **Adicionar a este computador**;
depois, volte em **Seus plugins**, abra **Sottile demo** e, em **Conectores → sottile-demo**, clique em
**Vincular** e entre com o Google.

O plugin fica instalado só naquele computador.

### claude.ai (navegador e celular)

Configurações → Conectores → **Adicionar conector personalizado**:
URL `https://demo.187-41-113-93.sslip.io/mcp`, nome "Sottile Demo", sem Client ID.

## Testar

Pergunte: **"com quem estou falando e o que eu posso ver?"**
