<div align="center">

# Lupa Forense

**Triagem local de texto oculto, metadados e integridade em PDF e DOCX.**

![Python](https://img.shields.io/badge/Python-3.11%2B-1f3a5f?style=flat-square&logo=python&logoColor=white)
![Plataforma](https://img.shields.io/badge/Linux%20%7C%20Windows-desktop-1f3a5f?style=flat-square)
![Rede](https://img.shields.io/badge/100%25%20local-sem%20upload-b5894a?style=flat-square)
![Licença](https://img.shields.io/badge/licen%C3%A7a-propriet%C3%A1ria-6b7280?style=flat-square)

</div>

---

> **Este repositório é uma vitrine técnica.** O produto existe, roda e está documentado aqui — o código-fonte é privado e disponível sob solicitação. Não há versão de demonstração para baixar.

## O problema

Uma petição chega em PDF ou DOCX. O que se vê na tela é o que o juiz, o advogado e o estagiário leem. Mas o arquivo pode conter mais do que a página mostra:

- texto renderizado com opacidade zero, modo de recorte ou cor branca sobre fundo branco;
- trechos que existem no XML do DOCX e não aparecem na visualização final (marcados como ocultos, excluídos em revisão ou dentro de códigos de campo);
- metadados que carregam frases inteiras — inclusive instruções dirigidas a quem for ler o documento por extração automática;
- nomes de ferramentas de IA no autor, no título ou no XMP, que não provam nada sozinhos, mas merecem contexto.

Nada disso se resolve abrindo o arquivo. E a conferência manual, página por página, não é viável em volume.

## O que o aplicativo faz

<img src="docs/video/demonstracao.gif" width="760" alt="Demonstração: análise de uma petição com texto invisível, detalhe do achado e prévia com destaques">

*Trecho da demonstração de 22 segundos, com documentos inteiramente fictícios. O vídeo completo está em [`docs/video/demonstracao.mp4`](docs/video/demonstracao.mp4).*

Você abre um PDF ou DOCX, o aplicativo lista os documentos analisados e mostra, para cada um, o que encontrou e onde. A tabela tem duas colunas — **tipo** e **localização** — e o painel inferior guarda o trecho completo e a justificativa técnica. O botão **Ver prévia** reúne todos os achados e desenha, sobre a página real do PDF, o contorno de cada área suspeita; a mesma tela exporta a página marcada em PNG. O relatório em texto sai com os achados, os metadados e os limites da análise, sempre com o **SHA-256** do arquivo examinado.

**Em nenhum momento o documento sai da máquina.** Não há conta, servidor, telemetria ou chamada de IA remota. O aplicativo abre sem internet.

## Telas

<table>
<tr>
<td width="50%"><img src="docs/screenshots/01-analise.png" alt="Tela de análise com cinco achados"><br><sub><b>Análise concluída.</b> Cinco achados para revisão e três metadados, com localização por página e área.</sub></td>
<td width="50%"><img src="docs/screenshots/02-detalhe.png" alt="Painel de detalhe com trecho e justificativa"><br><sub><b>Detalhe do achado.</b> Trecho completo e o motivo técnico, sem transformar indício em conclusão.</sub></td>
</tr>
<tr>
<td><img src="docs/screenshots/03-previa.png" alt="Prévia com destaques sobre a página do PDF"><br><sub><b>Prévia marcada.</b> Vermelho para o achado selecionado, dourado para os demais, sobre a página original.</sub></td>
<td><img src="docs/screenshots/04-documento-limpo.png" alt="Documento sem achados"><br><sub><b>Documento limpo.</b> Zero achados também é resultado: o relatório registra o que foi verificado e o que não foi.</sub></td>
</tr>
</table>

## Como funciona

<img src="docs/arquitetura.svg" width="900" alt="Arquitetura: entrada, leitura, motor de regras, evidência e saídas">

O caminho é curto de propósito. O PDF é lido pelo **PyMuPDF**, que expõe os rastros de texto — cor, opacidade, tamanho, modo de renderização e caixa —, e não apenas o texto extraído. O DOCX é lido como pacote OOXML: o XML do documento, os estilos (com herança), as revisões, os campos, cabeçalhos, rodapés, notas e comentários. Um motor de regras transforma cada sinal em um `Finding` imutável, com tipo, localização, trecho e motivo. A interface nunca decide pelo usuário: ela mostra a evidência e o lugar exato para conferência.

## O que detecta

| PDF | DOCX |
|---|---|
| Texto com renderização invisível ou opacidade ≈ 0 | Texto oculto por `vanish` direto, por estilo ou pelo padrão do documento |
| Cor quase branca | Cor de fonte branca |
| Fonte abaixo de 2 pontos | Texto preservado como exclusão de revisão |
| Texto com caixa fora da página | Código de campo não exibido |
| Texto extraído sem correspondência nos rastros de pintura | Possível instrução em parágrafo |
| Possível instrução no texto da página | — |
| Instrução em metadados e referência a ferramenta de IA | Instrução e referência a IA nos metadados |
| XMP, quando presente | Cabeçalhos, rodapés, notas e comentários |

Cada achado traz página e coordenadas (PDF) ou parte e parágrafo (DOCX). Áreas no topo e na base da página são anotadas como possíveis cabeçalho e rodapé.

## Decisões de engenharia

**Evidência, não veredito.** O aplicativo não diz “há fraude”. Ele diz “há um trecho invisível nesta coordenada, eis o trecho, confira o original”. Um alerta é um convite à revisão humana; metadados são normais em documentos. Essa escolha está escrita no código e no relatório.

**Modelo imutável.** `Analysis` e `Finding` são `dataclass(frozen=True)`: o resultado da análise não muda depois de produzido. O SHA-256 é calculado sobre os bytes efetivamente lidos, não sobre o caminho do arquivo.

**Limites explícitos, não silenciosos.** 50 MB por arquivo, 500 páginas, 2.000 achados, 120 MB de XML descompactado. Ao atingir qualquer limite, a análise para e o relatório declara o motivo — em vez de devolver um resultado parcial que parece completo.

**Superfície de ataque pequena.** O DOCX é lido como ZIP com verificação de tamanho por entrada; `DOCTYPE` e `ENTITY` são recusados antes do parse, o que fecha a porta para expansão de entidades. PDFs com senha não geram resultado parcial.

**Interface que não trava.** A análise roda em thread separada e devolve o resultado por uma fila; a janela continua respondendo enquanto o documento é lido.

**Atualização sem instalador.** O binário consulta releases do GitHub, compara versões e se substitui — com aviso e confirmação, nunca em silêncio.

## Números

| | |
|---|---|
| Linhas de aplicação | 1.638 |
| Linhas de teste | 558, em 6 arquivos |
| Testes | 38 |
| Dependência de runtime | uma (PyMuPDF) |
| Empacotamento | PyInstaller, binário único para Linux e Windows |
| Rede | nenhuma durante a análise |

<sub>Na suíte, 37 dos 38 testes passam no ambiente Linux usado para as capturas. O que falha compara a altura de um rótulo em pixels (16 px) e depende das métricas de fonte do sistema — é fragilidade do teste, não do aplicativo, e está registrada aqui em vez de escondida.</sub>

## Limites

- PDF digitalizado (imagem) não passa por OCR; texto dentro de imagens não é examinado.
- Cor branca e fonte pequena são indícios que dependem do fundo real da página.
- Camadas opcionais do PDF, cobertura por imagens e todos os modos de invisibilidade possíveis não são cobertos.
- O DOCX é analisado como OOXML; macros e objetos incorporados não são executados nem inspecionados.
- Triagem não é perícia e não substitui a revisão do original.

## Privacidade e licença

O aplicativo funciona offline e não envia documentos para lugar nenhum. O código-fonte é proprietário: **todos os direitos reservados**. Para avaliar o código em processo seletivo, auditoria ou parceria, solicite por e-mail — o acesso é concedido caso a caso.

## Sobre

**Igor Costa Tude de Cerqueira** — estudante de Ciência de Dados (Anhanguera), desenvolvedor autodidata. Este projeto reúne extração de documentos, regras de detecção, interface desktop e empacotamento em binário único — do primeiro parse ao instalador.

[GitHub](https://github.com/igortude) · [LinkedIn](https://www.linkedin.com/in/igortude) · igortude@gmail.com
