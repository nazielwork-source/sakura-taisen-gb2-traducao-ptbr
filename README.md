# sakura-taisen-gb2-traducao-ptbr
Tradução não oficial para o português do Brasil de Sakura Taisen GB2: Thunderbolt Sakusen (サクラ大戦GB2 サンダーボルト作戦, Game Boy Color, SEGA / RED / Jupiter, 2001).
Tradução e hacking: Nahka (2026).

O que está traduzido
Roteiro completo: 7.052 textos do roteiro principal (diálogos, perguntas, escolhas e narrações) e cerca de 6.100 falas de batalhas e eventos.
Menus e interface: título, prólogo, cadastro de nome e sexo, salvar e carregar, itens, status, técnicas e táticas, caderno de resgatados, perfis dos personagens, avisos de erro e créditos.
Gráficos:
logotipo "Sakura Wars" (com a animação de entrada da abertura), subtítulo "Operação Thunderbolt" e "PRESSIONE START";
tela final ("Fim"), aviso de dados corrompidos e aviso para Game Boy comum;
ícones das táticas (VEN, FLO, FOG, MON), botões "Mochila" e "Duas Mãos" e placa do Parque Mikasa.
Fonte de largura variável (VWF): texto proporcional, com acentos e quebra automática de linha.
Emblema: na plaquinha de quem fala sem rosto, o brasão 帝撃 virou o emblema tomoe em azul e branco.
Extras: menu de depuração, visualizador de flags e seletor de capítulos também estão em português.
Como aplicar o patch
Tenha a ROM original japonesa (.gbc, 4 MB) do seu próprio cartucho. A ROM não é distribuída aqui.
Cabeçalho: SAKURA2THUN, código BQYJ.
CRC32 47636A2C, SHA-1 13092603ea1d54264bc48f02c2796947badb462c.
Baixe o arquivo .ips em Releases.
Aplique o patch com um programa como Floating IPS (Flips) ou Lunar IPS. A ROM resultante continua com 4 MB.
Jogue em emulador de Game Boy Color (mGBA, SameBoy, BGB etc.) ou em hardware com flashcart.

O jogo é só para Game Boy Color. O aviso que aparece num Game Boy comum também foi traduzido.

Glossário e estilo
Sem honoríficos (-san, -kun etc.).
Tom casual e brasileiro; cada personagem fala do seu jeito:
Íris: chama o protagonista de "maninho".
Kanna e Kohran: usam "cê" e "tô".
Sumire: formal e esnobe.
Maria: calma.
Termos fixos:
花組 → Divisão da Flor
薔薇組 → Divisão Rosa
帝国華撃団 → Trupe de Assalto Imperial (abreviado "Trupe de Assalto" ou "Trupe")
帝国歌劇団 → Companhia de Teatro Imperial
帝劇 → Teatro Imperial
サクラ大戦 → Sakura Wars (no logotipo)
Problemas conhecidos
A partida inteira (todas as escolhas e finais) não foi testada de ponta a ponta.
A tela de nome só tem letras latinas; os botões "Hira" e "Kata" continuam lá, mas não fazem nada.
Saves feitos na versão japonesa com nome em kana mostram o nome com caracteres estranhos. Comece um jogo novo.
Relate qualquer texto cortado, glifo estranho ou travamento em Issues, com uma captura de tela e o ponto do jogo.
Como foi feito

Ferramentas escritas do zero em Python: extração e reinserção do roteiro e dos diálogos de batalha, recompressão de gráficos, fonte VWF em assembly SM83 e um emulador de Game Boy Color com depurador para testes. Tudo parte de scripts: a ROM traduzida é reconstruída a partir da original, sem editar bytes à mão.

Aviso legal

Projeto de fãs, sem fins lucrativos e sem relação com SEGA, RED ou Jupiter. Sakura Taisen / Sakura Wars é marca dos respectivos detentores. Este repositório contém apenas o patch; para usá-lo é necessário ter a ROM original.
