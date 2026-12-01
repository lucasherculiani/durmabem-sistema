# Durma Bem · Sistema da loja

Sistema de vendas e estoque que funciona no navegador, sem internet, e sincroniza entre computadores.

## Telas
- **Atendimento**: escolha o cliente (ou cadastre na hora), clique nos produtos, defina desconto, frete, pagamento/parcelas e entrega, depois clique em **Finalizar atendimento**. A baixa no estoque é automática.
- **Atendimento finalizado**: botões **Salvar PDF**, **Enviar no WhatsApp**, **Imprimir** e **Novo atendimento**.
- **Vendas**: histórico com filtros, faturamento do período, reenvio de PDF/WhatsApp e cancelamento (o estoque volta automaticamente).
- **Estoque**: entrada, saída e contagem de cada produto, alerta de estoque baixo e histórico de movimentações.
- **Clientes**: cadastro e histórico de compras.
- **Configurações**: dados da loja (aparecem no PDF), vendedores, mensagens do WhatsApp e backup.

## Como funciona o WhatsApp
1. Na hora de enviar aparecem duas opções: o **número do cadastro** ou **outro número**.
2. O sistema baixa o PDF e abre a conversa com o resumo da venda já escrito.
3. Arraste o PDF para a conversa (ou clique no clipe) e envie.

O WhatsApp não deixa nenhum site anexar o arquivo sozinho. Por isso, no computador, você precisa arrastar o PDF. No celular, use o botão **Compartilhar PDF**: ele manda o arquivo e o texto juntos.

**Sem internet:** clique em "Guardar para enviar depois". A venda fica em **Vendas › Aguardando WhatsApp** e aparece um aviso amarelo no topo. PDF e impressão funcionam normalmente offline.

---

## Endereços
- **Site da loja:** https://durmabemcolchoes.netlify.app/
- **Página de links (bio do Instagram):** https://durmabemcolchoes.netlify.app/links/
- **Sistema da loja:** https://durmabemcolchoes.netlify.app/sistema/

Os arquivos do sistema ficam na pasta `sistema/`; o site, em `index.html`, `links/` e `assets/`.

## Onde fica o sistema (histórico)
- **Endereço:** https://lucasherculiani.github.io/durmabem-sistema/
- **Código:** repositório GitHub `lucasherculiani/durmabem-sistema`. Publicação automática pelo GitHub Pages a cada atualização.
- **Login:** por usuário (ex.: `loja`). Para criar um novo usuário, peça ao Claude; por baixo, o Firebase guarda como `usuario@durmabem.com`.
- **Dados:** Firebase (Firestore + login por e-mail/senha). Regras de segurança em `firestore.rules`: só quem tem login lê e grava.

---

## Usar em outro computador
Abra o endereço do sistema e entre com usuário e senha. No Chrome ou Edge, clique no ícone **Instalar** da barra de endereço para ele virar um aplicativo com atalho na área de trabalho.
O **primeiro acesso** em cada computador precisa de internet. Depois disso, o sistema abre e funciona offline.

## Sem internet
Você pode vender, cadastrar clientes e mexer no estoque normalmente. O topo mostra **"Offline · salvo neste PC"**. Quando a internet voltar, tudo é enviado sozinho para a nuvem e para os outros computadores (o status muda para **"Sincronizado"**).

## Atualizar o sistema
Peça a alteração ao Claude. Ele altera o código e publica no GitHub. Os computadores pegam a versão nova sozinhos, na próxima vez que o sistema for aberto com internet.
Os dados (produtos, clientes, vendas) não precisam ser publicados: eles sincronizam sozinhos.

## Testar antes de configurar
Com o `config.js` vazio, o sistema roda em **modo local**: os dados ficam só naquele computador. Em **Configurações › Criar produtos de exemplo** você consegue testar tudo.
Para abrir localmente com o modo offline funcionando, use um servidor simples (ex.: extensão "Live Server" do VS Code). Abrir o index.html com duplo clique também funciona para testar, mas sem o modo offline e sem o logo no PDF.

## Arquivos
| Arquivo | Para quê |
|---|---|
| `config.js` | Dados do Firebase (o único arquivo que você precisa editar) |
| `index.html`, `app.js`, `style.css` | O sistema |
| `sw.js`, `manifest.webmanifest` | Funcionamento offline e instalação como app |
| `lib/`, `fonts/`, `img/` | Bibliotecas (PDF e Firebase), fonte Poppins e logo, tudo local |
| `firestore.rules` | Regras de segurança do banco (publicadas no console do Firebase) |
