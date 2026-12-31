# Caverna da Ilusão

Protótipo de um jogo de aventura 3D com classes e dados no estilo dos RPGs de mesa, que roda no navegador, no celular e no PC, sem instalar nada.

- O jogo inteiro está em `site/index.html`, feito com Three.js e sem etapa de build.
- Os ajustes de velocidade, dano e inimigos ficam no bloco `CFG`. Os textos da história ficam em `FALAS`.
- Cada mudança na branch `main` publica o jogo pelo GitHub Actions no GitHub Pages.

## Regras

- Cada golpe rola um d20: 20 dobra o dano e 1 causa metade.
- Na masmorra, um teste de Percepção decide se Téo percebe o perigo do baú.
- Juba é maga: magia de longe com o cajado e Bola de fogo.
- Téo é ladino: duas adagas e uma bomba de fumaça. O golpe que sai da fumaça tem vantagem: rola dois dados e fica com o maior.
- Nanda, a bárbara, entra depois dos goblins. O machado é lento e forte, e a Fúria derruba quem está perto e aumenta o dano.
- Raí entra na masmorra. Ele usa um arco de madeira, e a flecha de raízes prende: quem está preso apanha com vantagem.

## Controles

| | Celular | PC |
| --- | --- | --- |
| Andar | lado esquerdo da tela | WASD |
| Atacar | botão grande | clique ou J |
| Poder especial | botão verde | E |
| Esquivar | Esquiva | Espaço |
| Trocar de herói | Trocar | Q |
| Mudar a câmera | botão da câmera | C |

## Créditos

This work includes material from the System Reference Document 5.2.1 (“SRD 5.2.1”) by Wizards of the Coast LLC, available at https://www.dndbeyond.com/srd. The SRD 5.2.1 is licensed under the Creative Commons Attribution 4.0 International License, available at https://creativecommons.org/licenses/by/4.0/legalcode.
