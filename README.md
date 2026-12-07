# Futmesa 3D (Godot 4.3+)
Abra a pasta no Godot 4.3+ (Import > project.godot) e aperte F5.

## Status honesto — FASE 1 (base 3D), NÃO TESTADA NO EDITOR
Escrita sem Godot disponível no ambiente de geração. Pode haver erros de sintaxe a corrigir ao abrir.
Implementado: arena octogonal (8 paredes com colisão), mesa com rede baixa, bola física,
jogador de blocos com câmera, animação direcional procedural (frente/trás/lados/diagonais),
peito/cabeceio/chapa/matada (com tempo de carga), personalização de bola e mesa por PNG/JPG (salva em user://).
Controles: ver HUD na tela.

## Pendente (fases 2–6)
Regras de toque/pontuação, saque, menu, HUD/placar, controles mobile, cutscenes, áudio,
modos, tutorial, espectador, multiplayer autoritativo (ENet/Godot high-level), animações
via AnimationTree/BlendSpace2D com clipes autorais, modelos/texturas finais.

## Android / APK (adicionado)
Controles de toque: joystick (esquerda; puxar até a borda = correr), arrastar à direita = câmera,
botões PULAR, PEITO, CHAPA, CABEÇA, MATADA (segure ~1,2 s e solte), BOLA/MESA (escolher imagem), RESET.

### Opção A — pelo Godot (mais simples)
1. Godot 4.3 > Editor > Gerenciar Templates de Exportação > baixar.
2. Editor > Configurações do Editor > Exportar > Android: definir Android SDK e JDK 17
   (ou use "Projeto > Instalar Modelo de Build Android" só se usar Gradle; aqui não é necessário).
3. Projeto > Exportar > Android > "Exportar projeto" (debug) gera o .apk. Instale no celular
   (ative "fontes desconhecidas") ou use o Deploy com depuração USB.
Se o preset não aparecer, crie um novo preset Android com arm64-v8a.

### Opção B — GitHub Actions (sem instalar nada)
Suba a pasta para um repositório GitHub, abra Actions > Build APK > Run workflow,
baixe o artefato `futmesa3d-apk`. Workflow não testado; ajuste caminhos do SDK se falhar.
