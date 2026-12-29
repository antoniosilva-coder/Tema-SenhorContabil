# Tema Senhor Contábil — Chrome

**Versão da extensão: 1.8 — revisão de distribuição**  
**ID: blebikojnakioblpeacdnnphclgeeaha**

Projeto da 1.7.6 atualizado com os arquivos extraídos do CRX 1.7.6.4.
Extensão Manifest V3 para nova guia corporativa, atalhos e configuração por setor.

## Novidade 1.8

- Capturar área bloqueia cliques, arraste e rolagem durante a seleção.
- Sobras de cor lisa nas bordas do print de área são cortadas.
- Nova tentativa com resolução menor quando o Chrome solta a captura.
- Capturar área funciona na nova guia do tema.

## Novidade 1.7.6.11

- Menu: **Tela inteira** (com ou sem barra de rolagem) e **Capturar área**.
- Capturar área: destaque sob o mouse; clique captura, setas ajustam, Esc cancela.

## Novidade 1.7.6.10

- Tela do print mais simples, com tema claro ou escuro conforme o sistema.

## Novidade 1.7.6.9

- Corrigida a página inteira que repetia a mesma tela em alguns sites.

## Novidade 1.7.6.8

- Tela do print redesenhada com a identidade da Senhor Contábil.

## Novidade 1.7.6.7

- **Print da página inteira** não rola mais a página: usa a permissão `debugger`.
  Instalada por política (`force_installed`), o Chrome não mostra o aviso de depuração.
  Em instalação manual, aparece uma faixa de aviso durante a captura.
- Atualizações manuais podem exigir que o usuário aceite a nova permissão.

## Novidade 1.7.6.6

- Menu do botão direito: **Print da tela** e **Print da página inteira**.
  O Chrome agrupa as duas opções no submenu **Tema Senhor Contábil**.
- O resultado abre em uma nova guia, com **Baixar PNG** e **Copiar imagem**.
- Permissões novas: `contextMenus`, `activeTab` e `scripting` (acesso só à guia em que o menu é usado).

## Novidade 1.7.6.5

- Atalho **Compliance** adicionado ao menu **Seus favoritos**, após Meet.
- Endereço: `https://compliance.senhorcontabil.com.br/`.
- Ícone enviado preservado em `extension/assets/compliance.ico`.
- Listas locais e configuração geral de publicação atualizadas.

## Alterações da migração anterior

- Nova guia, identidade visual, ícones e atalhos da 1.7.6.4 preservados.
- Configuração geral remota com cache de 30 segundos e fallback incluído no pacote.
- Campo `perfilAcesso` para identificação administrativa; ele não controla acesso a sites.
- Diagnóstico corrigido para mostrar configuração final, política recebida, origem e falhas de consulta.
- Removidos motor de bloqueio, blocklists, página de bloqueio e exemplos de regras de sites.
- Manifesto da migração solicitava somente `storage` e mantinha a chave pública e o ID existentes.

## Testar localmente

1. Extraia este pacote.
2. Abra `chrome://extensions` e ative **Modo do desenvolvedor**.
3. Clique em **Carregar sem compactação** e selecione a pasta `extension`.
4. Abra uma nova guia.
5. Nos detalhes da extensão, abra **Opções da extensão** para ver o diagnóstico.

## Configuração

A ordem de precedência é:

1. `extension/config-default.js`: configuração básica e atalhos padrão;
2. `extension/config-geral-default.json`: configuração geral incluída no pacote;
3. `config-geral.json` remoto ou seu último cache válido;
4. política de setor recebida de `chrome.storage.managed`.

Arrays como `atalhos` e `appsGoogle` são substituídos integralmente pela camada seguinte.
Os dados remotos usam timeout de 4 segundos. O cache é aproveitado durante 30 segundos;
se a consulta falhar, a última configuração válida é aplicada sobre o fallback local.
A consulta acontece ao abrir a página e nas atualizações já feitas pela nova guia.
Não há serviço em segundo plano consultando dados com o navegador fechado.

O endereço remoto vem do arquivo local `config-geral-default.json`.
Para permitir que o setor altere `configGeralUrl`, defina
`permitirOverridesInfraPorPolitica: true` nesse arquivo local e gere outro CRX.
Alterar essa opção apenas no JSON remoto não habilita a substituição.
Um endereço configurado precisa usar HTTPS; HTTP é aceito apenas em localhost.
Como não há permissão de acesso a hosts, um servidor remoto personalizado precisa
permitir a leitura via CORS pela origem da extensão.

Consulte `CONFIGURAR-POR-SETOR.md` e os exemplos de `deployment/configs-setores/`.

## Publicação

O diretório `PUBLICAR-NO-GITHUB/` contém os três arquivos prontos para publicar na raiz do GitHub Pages.
O CRX 1.8 é o mesmo arquivo assinado fornecido pelo proprietário. Sua assinatura RSA/SHA-256,
ID e conteúdo foram validados contra a pasta `extension`. Não é necessário recompilar.
A versão e todas as funcionalidades da extensão permanecem inalteradas.

Publique apenas os três arquivos desse diretório, preferencialmente no mesmo commit.
Não publique a PEM, os scripts ou o projeto-fonte. Preserve o wallpaper remoto já utilizado.

Veja `IMPLANTACAO-CHROME-160.md` antes de aplicar políticas. A instalação corporativa no Windows
exige Chrome Enterprise Core, AD ou Entra ID compatível. O login em um perfil corporativo
não garante o registro do navegador. Nenhum arquivo CRX pode alterar essa condição.

O modelo padrão configura apenas o ID do Tema. O modelo estrito é opcional e bloqueia outras
extensões; não é indicado para corrigir este incidente. O script Windows é de aplicação explícita,
não altera tema, modo anônimo ou modo visitante, e preserva os outros itens de ExtensionSettings.

## Validação

Execute `node tests/validar-configuracao.cjs` para verificar precedência,
cache, fallback de rede e tratamento da URL por política.

Execute também `python3 publisher/validar-crx.py` (Python 3 e OpenSSL) para conferir
assinatura, ZIP interno, chave pública, ID, manifesto, XML, configuração e igualdade com os fontes.
Os testes de configuração usam simulações das APIs do Chrome e das respostas de rede.
O teste de instalação gerenciada no ambiente da empresa continua necessário.

## Publicar o atalho Compliance

Publique também o `config-geral.json` atualizado deste pacote. Se o JSON remoto
ou uma política de setor já definir `appsGoogle`, essa lista substitui o menu
local inteiro. Nesse caso, inclua o item Compliance também nessa lista:

```json
{
  "nome": "Compliance",
  "url": "https://compliance.senhorcontabil.com.br/",
  "icone": "assets/compliance.ico",
  "fallback": "C",
  "iconeLargo": false
}
```

Não é necessário hospedar o ícone externamente: ele está no pacote da extensão.
