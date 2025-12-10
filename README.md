# Projeto: Game Engine Shoot’em Up (SDL/C++)

Este repositório contém o desenvolvimento de uma game engine de baixo nível, voltada ao gênero **vertical scroller shoot’em up**.  

## Status do Projeto
✅ **Concluído**  
O código-fonte será submetido em breve. Atualmente o projeto está passando por ajustes, incluindo:
- Remoção de trechos comentados e *TODOs* antigos.  
- Melhorias de organização na estrutura do código e diretórios.  
- Configuração do `.gitignore` para lidar com bibliotecas externas (APIs e DLLs do **FMOD**). 

## 🛠️ Dependências e Compilação
Para compilar e executar o projeto, é necessário **baixar e incluir as bibliotecas (DLLs)** do **FMOD Studio API, versão 1.09.09**.

As DLLs necessárias (que podem ser obtidas gratuitamente em [https://www.fmod.com/download](https://www.fmod.com/download)) são:
* `fmod.dll`
* `fmod64.dll`
* `fmodstudio.dll`
* `fmodstudio64.dll`

Após baixar, insira todas essas DLLs diretamente na pasta de binários (`bin/`) do projeto.

## Objetivo
Disponibilizar uma base técnica robusta e de código aberto para desenvolvedores independentes e para a comunidade acadêmica, com foco em engenharia de software aplicada ao desenvolvimento de jogos.

## Observações
- A build pode ser encontrada na seção de arquivos deste repositório ou em **Releases**. 
- As instruções de compilação e execução serão adicionadas junto com o código.  

### Nota sobre o Áudio (FMOD)
O FMOD foi escolhido como sistema de áudio devido à **indisponibilidade de um *mixer* estável para a SDL3** no momento do desenvolvimento (o SDL3\_mixer). O FMOD oferece uma **API de áudio gratuita** para projetos independentes de baixo orçamento e demonstra uma solução robusta e de nível industrial para o gerenciamento de som.