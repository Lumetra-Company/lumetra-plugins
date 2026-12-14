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

Depois, no Claude Code: `/mcp` → `plugin:sottile-demo:empresa` → Authenticate → entre com o Google.

### Claude Desktop

**+ → Add plugins** → adicione o marketplace `Lumetra-Company/lumetra-plugins` → instale
`sottile-demo` → em Configurações → Plugins, clique em **Vincular** no conector `empresa` e entre com o Google.

### claude.ai (navegador e celular)

Configurações → Conectores → **Adicionar conector personalizado**:
URL `https://demo.187-41-113-93.sslip.io/mcp`, nome "Sottile Demo", sem Client ID.

## Testar

Pergunte: **"com quem estou falando e o que eu posso ver?"**
