# Password Show: manual do utilizador

O resumo e a instalação estão no [README](../README.pt.md). Aqui está o manual em português de Portugal.

## O que faz e como funciona
Com um clique, os campos de palavra-passe da página passam a texto visível, e outro clique restaura-os tal como estavam. A extensão apenas altera a forma como o campo é apresentado: nunca lê, copia nem envia o conteúdo.

**Privacidade.** Só atua na página ativa (permissão `activeTab`). As palavras-passe e o conteúdo da página nunca são lidos, copiados, registados nem guardados (verificado por um teste). O único pedido de rede é a verificação de atualizações, que não envia credenciais nem cookies. Sem análises.

## Funcionalidades

- **Um clique.** Ícone da barra ou atalho do teclado mostra todos os campos de palavra-passe; repetir para os esconder.
- **Iframes e campos novos.** Cobre iframes da mesma origem e campos acrescentados enquanto as palavras-passe estão visíveis.
- **Só o que mostrou.** Só esconde os campos que mostrou. Os outros campos nunca mudam.
- **Botão do olho opcional.** Dentro de cada campo, com Tab, e esconde a palavra-passe antes de enviar o formulário.
- **Limites.** Não cobre iframes de outra origem nem shadow DOM fechado. O botão do olho também não chega ao shadow DOM aberto.

## Instalação

1. Descarregar `almighty-password-show-opera.zip` (Opera) ou `almighty-password-show-chrome.zip` (Chrome) da [versão mais recente](https://github.com/pmsnascimento/almighty-password-show/releases/latest) e descompactar para uma pasta permanente.
2. Abrir `opera://extensions` ou `chrome://extensions` e ligar o modo de programador (**Developer mode**).
3. Premir **Load unpacked** (carregar sem compactação) e selecionar essa pasta.

## Como usar

1. Abrir a página com o campo da palavra-passe.
2. Clicar no ícone do Password Show ou carregar no atalho. Todos os campos de palavra-passe mostram o texto.
3. Clicar outra vez para os esconder. Só se escondem os campos que ele mostrou; os outros campos de texto nunca são alterados.
4. Opcional: em **Opções**, ligar o botão do olho. O botão põe um olho dentro de cada campo de palavra-passe, alcançável com Tab, e esconde a palavra-passe antes de enviar o formulário.

![O botão do olho nos campos de palavra-passe de um formulário de demonstração](screenshots/pt/eye.png)

![O separador Estado](screenshots/pt/status.png)

O atalho sugerido é **Alt+Shift+Y**. Se o navegador não o atribuir, ou se for preferido outro, é possível escolher um atalho em `chrome://extensions/shortcuts` (Opera: `opera://extensions/shortcuts`).

## Definições

Clicar com o botão direito no ícone e escolher **Opções**. Separadores: Estado, Definições, Monitorização, Sobre. As **Definições** têm o tema, o interruptor da monitorização e o ícone do olho (desligado por defeito), e mostram o atalho. **Exportar** e **Importar** usam um ficheiro JSON; o ícone do olho não faz parte dele, porque o navegador tem de pedir esse acesso. **Repor** restaura as predefinições.

![O separador Definições](screenshots/pt/settings.png)

## Monitorização

O separador **Monitorização** tem o registo (nível, tamanho do ficheiro, ficheiros a manter, retenção, **Copiar info**) e um gráfico de recursos com os períodos ao vivo, 1 h, 24 h e 7 d. O código só é carregado quando o separador é aberto. O interruptor **Monitorização** (também nas Definições) pára a amostragem e a escrita do histórico; o histórico e o registo ficam.

- A memória é a memória JavaScript da janela aberta, não a do processo em segundo plano.
- O disco usado é a estimativa do navegador para os dados guardados. Os navegadores não dão às extensões valores de CPU nem de E/S de disco.
- O histórico grava-se depois de aberto o separador, enquanto a janela estiver aberta.
- Não há pasta de registos nem pasta de configuração.

![O separador Monitorização](screenshots/pt/monitoring.png)

## Adicionar um idioma

Estão incluídos o inglês e o português europeu. A língua é escolhida no separador **Sobre**. Qualquer pessoa pode adicionar uma tradução. Não é necessário recompilar.

1. Abrir o separador **Sobre** e premir **Exportar inglês**.
2. Preencher `_code` (curto e único, por exemplo `fr` ou `x-minha`) e `_name` (o nome que aparece na lista) e traduzir os textos. As chaves mantêm-se.
3. Premir **Importar idioma** e escolher o ficheiro (até 1 MB). A extensão verifica-o e a língua passa a constar da lista.

Um ficheiro com chaves em falta, chaves desconhecidas ou textos vazios é recusado. A língua importada fica guardada no armazenamento da extensão. As traduções podem ser enviadas através de Issues.

## Atualizações

![O separador Sobre](screenshots/pt/about.png)

A extensão apenas procura atualizações: nada é descarregado nem instalado automaticamente e não há notificação.

- **Quando:** ao abrir o separador **Sobre** pela primeira vez, com **Procura automática** ligada (predefinição), e com **Procurar agora**. Não há procura em segundo plano.
- **O que é enviado:** um pedido à API pública de versões do GitHub (`api.github.com`), sem credenciais nem cookies. Como em qualquer pedido web, o GitHub vê o endereço IP.
- **Resultado:** a versão mais recente é indicada no separador e o botão **Obter** abre a página de versões no GitHub. Sem versão mais recente, o botão mostra **Atualizado**.
- **Desligar:** **Sobre** > **Atualizações** > **Procura automática**. **Procurar agora** continua a funcionar.
- **Para atualizar:** descarregar o novo zip, substituir os ficheiros na mesma pasta e recarregar a extensão na página de extensões. Manter a mesma pasta conserva as definições e os dados.

## Comunicar um problema

O separador **Sobre** tem o botão **Comunicar**, que abre o formulário de comunicação de problemas. A pré-visualização é exatamente o que sai: endereços, caminhos, emails, chaves e dados parecidos são removidos. **Guardar zip** descarrega-o, **Copiar** copia-o e **Abrir pedido** abre um pedido novo no GitHub com o tipo e a descrição preenchidos; o zip é anexado lá manualmente. Depois de um erro inesperado, o arranque seguinte mostra o formulário uma vez.

Nenhum dado é recolhido nem enviado sem um clique explícito: sem telemetria, sem envios automáticos ou em segundo plano. O único pedido de rede da extensão é a verificação de atualizações, que pode ser desligada.

Os **Registos** levam a última sessão (desde o arranque do navegador), as últimas 24 horas (por defeito) ou os últimos 7 dias, até 2 MB de texto. **Adicionar** anexa capturas de ecrã ou outros ficheiros escolhidos manualmente (no máximo 5 ficheiros e 10 MB no total; nomes inseguros são recusados). Os nomes são limpos, mas o conteúdo **não é censurado**; vai só para o zip.

![O formulário Comunicar um problema](screenshots/pt/report.png)

## Licença

Utilização pessoal gratuita. Não é permitida utilização comercial, cópia nem engenharia inversa. Ver [LICENSE](../LICENSE).
