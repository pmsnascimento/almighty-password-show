English: [README.md](README.md)

<p align="center"><img src="assets/logo.svg" width="96" alt="Logótipo do Almighty Password Show"></p>

# Almighty Password Show: mostrar as palavras-passe de uma página com um clique

Uma extensão para Opera e Chrome passa os campos de palavra-passe a texto visível e repõe-nos, inteiramente dentro do navegador.

Opera e Chrome · Sem conta, sem nuvem · Utilização pessoal gratuita

## Capturas de ecrã

![O botão do olho nos campos de palavra-passe de um formulário de demonstração](docs/screenshots/pt/eye.png)

![O separador Estado](docs/screenshots/pt/status.png)

![O separador Definições](docs/screenshots/pt/settings.png)

![O separador Sobre](docs/screenshots/pt/about.png)

## O que resolve

Uma palavra-passe escrita como pontos é fácil de errar, e uma longa é difícil de verificar. Um clique ou um atalho mostra todos os campos de palavra-passe da página, para confirmação antes do envio.

## Como funciona

1. Um clique no ícone da barra, ou **Alt+Shift+Y**, executa a extensão no separador ativo.
2. Cada campo de palavra-passe passa a campo de texto, incluindo os campos acrescentados depois.
3. Um segundo clique repõe apenas os campos alterados.

## Funcionalidades

- **Um clique.** Ícone ou atalho, para mostrar e esconder.
- **Campos novos.** Os campos acrescentados depois também são abrangidos.
- **Reposição segura.** Os outros campos de texto nunca são alterados.
- **Botão do olho.** Opcional, dentro de cada campo de palavra-passe, alcançável com Tab.
- **Limites.** Os iframes de outra origem e o shadow DOM fechado não são abrangidos.

## Privacidade e dados

- As palavras-passe e o conteúdo da página nunca são lidos, copiados, registados nem guardados.
- Com o botão do olho desligado, a extensão atua apenas no separador ativo, após um clique ou o atalho. O botão do olho requer acesso às páginas web, pedido ao ser ligado.
- Definições, idiomas, contagens e registos ficam no navegador.
- O único pedido de rede é a verificação de atualizações, sem credenciais nem cookies. Ocorre ao abrir o separador Sobre ou com **Procurar agora**. Apenas verifica: nada é descarregado nem instalado. Para desligar: Sobre > **Procura automática**. Sem análises.

## Idiomas

A interface está em ficheiros de idioma simples. Qualquer pessoa pode adicionar um idioma em falta sem alterar a aplicação. Ver [Adicionar um idioma](docs/manual.pt.md#adicionar-um-idioma).

## Obter

Descarregar o zip para Opera ou Chrome da [versão mais recente](https://github.com/pmsnascimento/almighty-password-show/releases/latest). Início rápido: descompactar e usar **Load unpacked** em modo de programador.

Manual: [Português](docs/manual.pt.md) · [English](docs/manual.md)

## Licença

Utilização pessoal gratuita. Não é permitida utilização comercial, cópia nem engenharia inversa. Ver [LICENSE](LICENSE).

## Detalhes técnicos

Manifest V3 · JavaScript · activeTab · scripting · IndexedDB
