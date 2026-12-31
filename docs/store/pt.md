# Almighty Password Show: ficha da loja

## Resumo

Mostrar e ocultar as palavras-passe de uma página com um clique, para confirmar o texto antes de enviar o formulário.

## Descrição

Uma palavra-passe escrita como pontos engana-se com facilidade e, sendo comprida, é difícil de confirmar. O Password Show revela os campos de palavra-passe da página com um clique e volta a escondê-los.

Funcionalidades

- Um clique no ícone da barra mostra todos os campos de palavra-passe e outro clique esconde-os.
- Atalho de teclado: é sugerido Alt+Shift+Y. Se o navegador não o atribuir, é possível escolher um na página de atalhos de extensões.
- Abrange molduras do mesmo site e campos acrescentados enquanto as palavras-passe estão visíveis.
- Só voltam a ser escondidos os campos que a extensão mostrou. Os outros campos de texto nunca mudam.
- Botão do olho opcional dentro de cada campo de palavra-passe, acessível com a tecla Tab. Uma palavra-passe mostrada com ele volta a ser escondida antes de o formulário ser enviado.
- Português europeu e inglês. É possível importar outras línguas a partir de um ficheiro.

A saber

- Não são abrangidas molduras de outro site nem shadow DOM fechado. O botão do olho também não chega ao shadow DOM aberto.

Privacidade

- As palavras-passe e o conteúdo das páginas nunca são lidos, registados nem guardados.
- Com o botão do olho desligado, nada corre numa página antes de um clique no ícone ou do uso do atalho.
- Sem estatísticas de utilização e sem conta.
- As definições, as contagens de utilização e um registo de mensagens fixas ficam no navegador. Os endereços das páginas nunca são guardados.
- O único pedido de rede é a procura de uma versão nova. Consulta a API pública de versões do GitHub ao abrir o separador Sobre (pode ser desligada) ou com Procurar agora, sem chaves de acesso nem cookies. Apenas procura: nada é descarregado nem instalado automaticamente. Desliga-se em Sobre > Atualizações > Procura automática.
- Um relatório de problema só sai quando é enviado pelo utilizador. Endereços, caminhos, emails e chaves são removidos do texto e há uma pré-visualização antes. Os ficheiros anexados não são alterados.

## Justificação das permissões

### activeTab

Dá acesso ao separador atual apenas depois de um clique no ícone ou do uso do atalho.

### scripting

Alterna os campos de palavra-passe desse separador entre escondidos e visíveis, e acrescenta ou retira o código do botão do olho quando essa opção é ligada ou desligada.

### Permissões opcionais de sites (http://*/*, https://*/*)

Usadas apenas pelo botão do olho, que tem de aparecer em qualquer página com um campo de palavra-passe. Nada é concedido na instalação: o navegador pede acesso quando a opção é ligada, e desligá-la retira esse acesso.

## Novidades

### Versão 0.9.3

- Uma moldura carregada enquanto as palavras-passe estão visíveis já não é revelada pelo clique que as oculta.
- Dois cliques rápidos no ícone são tratados um após o outro.
- Dados guardados danificados já não impedem as contagens do estado, o registo nem o relatório de problemas.
- A verificação de atualizações desiste ao fim de 10 segundos.
- O relatório de problemas também remove valores escritos como senha ou palavra-chave.

### Versão 0.9.2

- O atalho sugerido passa a ser Alt+Shift+Y, porque o Chrome usa Alt+Shift+P.
- O atalho de teclado passa a ser descrito como sugerido: o navegador pode não o atribuir.
- Os textos em português passam a usar uma forma impessoal.

### Versão 0.9.1

- Novo separador Estado, com o estado atual, contadores e quadros de resumo.
- Campos numéricos melhorados, com botões próprios, roda do rato e setas do teclado.
- Botões do mesmo tamanho, interruptores nas opções de ligar e desligar e cores e dicas atualizadas.
- O separador Sobre passa a ter uma só ligação para as outras aplicações.
